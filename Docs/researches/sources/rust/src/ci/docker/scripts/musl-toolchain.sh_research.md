# Research: sources/rust/src/ci/docker/scripts/musl-toolchain.sh

## Purpose
This script builds a full musl cross C toolchain with `musl-cross-make` and prepares runtime symlinks for Rust musl CI targets.

## Important APIs/Data Structures
Inputs are `ARCH`, derived `TARGET=$ARCH-linux-musl`, `OUTPUT=/usr/local`, and optional `REPLACE_CC`. It pins a `musl-cross-make` commit and builds musl 1.2.5 with Linux headers 4.19.88 from Rust CI mirrors.

## Control Flow
The script sets `CFLAGS` for PIC and debug info, clones `musl-cross-make`, checks out a pinned commit, copies CVE patches into the musl patch directory, builds and installs the toolchain, adds the musl loader path under `/lib`, and optionally replaces generic `cc`, `gcc`, `c++`, and `g++` with target symlinks.

## Dependencies
It depends on git, Make, network access, `/build/musl-cve-2026-*.diff`, musl-cross-make prerequisites, and write access to `/usr/local`, `/lib`, and `/etc`.

## Integration Points
Rust musl Docker images use the produced `$TARGET-gcc` and musl sysroot to build and test musl standard libraries and distribution artifacts.

## Risks
Pinned patches must match musl 1.2.5. Replacing generic compilers can affect unrelated build steps in the same image.

## Test/Build Signals
Signals are successful `make install`, presence of `/usr/local/$TARGET`, valid musl loader symlink, and downstream Rust musl builds linking and running.
