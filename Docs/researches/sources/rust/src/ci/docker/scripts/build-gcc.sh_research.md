# Research: sources/rust/src/ci/docker/scripts/build-gcc.sh

## Purpose
This script builds GCC from a Rust CI mirror and installs it into `/rustroot` for Docker-based Rust CI builds.

## Important APIs/Data Structures
`GCC` comes from `GCC_VERSION`, and `GCC_BUILD_TARGET` controls an i686-specific library workaround. The script uses `hide_output` from `shared.sh` for configure, build, and install.

## Control Flow
It downloads `gcc-$GCC.tar.xz`, patches `contrib/download_prerequisites` to use HTTPS, downloads prerequisites, configures GCC for C and C++, builds and installs it, symlinks `/rustroot/bin/cc` to `gcc`, cleans sources, and hardlinks 32-bit libraries for i686 builds.

## Dependencies
It depends on curl, xzcat, tar, sed, GCC prerequisite download scripts, Make, and root write access to `/rustroot`.

## Integration Points
`build-clang.sh` uses the resulting GCC and plugin headers. Rust Docker images use `/rustroot` as a compiler root for building LLVM and Rust.

## Risks
The prerequisite download patch is tied to GCC script internals. i686 library link assumptions may break if GCC layout changes.

## Test/Build Signals
Signals include successful GCC configure/build/install and later Clang or Rust builds resolving `/rustroot/bin/gcc`.
