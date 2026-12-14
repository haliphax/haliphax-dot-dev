---
title: Installing Canon Pixma MG2900 drivers in modern Ubuntu
tags: ["post", "linux"]
layout: post
---

I've got a trusty Canon Pixma MG2900 series all-in-one printer/scanner combo
that I have been using for _years_, and it has served me well. For the most
part, it has run flawlessly for its entire lifetime, but getting it
_recognized_ becomes more and more difficult with each passing release of
pretty much any Linux distribution I happen to be using. The latest hurdle
nearly knocked it out completely -- Ubuntu 25.10 stopped shipping the necessary
dependency packages for Canon's Linux drivers (for the MG2900 series, at least).
It took an entire evening of tinkering with it after wrestling with the idea of
replacing the printer, but I believe I've got a working solution I can share
with others.

The solution? Extract the Canon driver package manually to yank out the CUPS
filters, download the old dependency libraries from the Ubuntu Noble package
repository, and force-load the older libraries when calling the CUPS filters by
using wrapper scripts. To save you the trouble of a drawn-out blog post
blathering on about _the process_, here are the key points:

- `cnijfilter2` needs `libxml2`, but Ubuntu now has `libxml2-16` and they do not
  have compatible ABIs
- Same story (basically) for `libicu74`

Since I plan on referring back to this post myself the next time I have to
install the goddamned printer driver on another system, I created a script (use
at your own risk!) to automate the majority of this:

```bash
#!/usr/bin/env bash
# Install Canon MG2900 drivers (and potentially other models) in Ubuntu 25.10+
# by wrapping the CUPS filters with launch scripts that link the legacy
# dependencies (libxml2, libicu74) that are no longer included in Ubuntu.

set -euo pipefail

if [[ $EUID -ne 0 ]]; then
    echo "Run with sudo: sudo $0 /path/to/canon-driver.deb" >&2
    exit 1
fi

if [[ $# -ne 1 || ! -f "$1" ]]; then
    echo "Usage: sudo $0 /path/to/canon-driver.deb" >&2
    exit 2
fi

DEB=$(realpath "$1")
WORK=$(mktemp -d)
LEGACY=/opt/canon-legacy
FILTER_DIR=/usr/lib/cups/filter
BIN_DIR=/usr/bin

cleanup() { rm -rf "$WORK"; }
trap cleanup EXIT

# Fetch Noble's older runtime packages without installing them on the host.
mkdir -p "$WORK/noble-lists"
cat >"$WORK/noble.list" <<'EOF'
deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble main universe
EOF

sudo apt-get \
  -o Dir::Etc::sourcelist="$WORK/noble.list" \
  -o Dir::Etc::sourceparts="-" \
  -o Dir::State::lists="$WORK/noble-lists" \
  update

(
  cd "$WORK"
  apt-get \
    -o Dir::Etc::sourcelist="$WORK/noble.list" \
    -o Dir::Etc::sourceparts="-" \
    -o Dir::State::lists="$WORK/noble-lists" \
    download libxml2 libicu74
)

mkdir -p "$WORK/extracted" "$LEGACY"
dpkg-deb -x "$DEB" "$WORK/extracted"

for package in "$WORK"/*.deb; do
    dpkg-deb -x "$package" "$LEGACY"
done

LIBDIR="$LEGACY/usr/lib/x86_64-linux-gnu"
for lib in libxml2.so.2 libicuuc.so.74; do
    if ! find "$LEGACY" -name "$lib" -print -quit | grep -q .; then
        echo "Missing $lib in downloaded packages." >&2
        exit 1
    fi
done

install -d "$FILTER_DIR" "$BIN_DIR"

# Install Canon programs from the extracted driver package.
for name in cmdtocanonij2 rastertocanonij tocnpwg; do
    src=$(find "$WORK/extracted" -type f -name "$name" -print -quit)
    if [[ -z "$src" ]]; then
        echo "Could not find $name in the Canon .deb." >&2
        exit 1
    fi

    case "$name" in
        tocnpwg) dest="$BIN_DIR/$name" ;;
        *)       dest="$FILTER_DIR/$name" ;;
    esac

    install -m 755 "$src" "$dest.real"

    # Load legacy dependencies only for this Canon executable.
    cat >"$dest" <<EOF
#!/bin/sh
export LD_LIBRARY_PATH="$LIBDIR\${LD_LIBRARY_PATH:+:\$LD_LIBRARY_PATH}"
exec "$dest.real" "\$@"
EOF
    chmod 755 "$dest"
done

ldconfig
systemctl restart cups

echo "Installed Canon filters and private legacy libraries."
echo "Check dependencies with:"
echo "  ldd $FILTER_DIR/rastertocanonij.real | grep 'not found' || true"
echo "  ldd $FILTER_DIR/cmdtocanonij2.real | grep 'not found' || true"
echo "  ldd $BIN_DIR/tocnpwg.real | grep 'not found' || true"
echo "Then retry a print job and inspect /var/log/cups/error_log if it fails."
```

Cheers!
