# Research: sources/rust/src/ci/docker/scripts/musl.sh

## Purpose
This script builds and installs a standalone static musl libc for a named tag used by Rust CI.

## Important APIs/Data Structures
Input `TAG` controls install prefix `/musl-$TAG`. `MUSL=musl-1.2.5` pins the source version. Inline patches cover CVE-2025-26519, and external patch files cover later musl CVEs.

## Control Flow
If the musl source directory is absent, it downloads and extracts musl, applies inline and file-based security patches, configures with `--enable-debug --disable-shared --prefix=/musl-$TAG`, builds with special `AR` and `RANLIB` flags for i586/i686, installs, and cleans.

## Dependencies
It depends on curl, tar, patch, Make, a C toolchain, and `/build/musl-cve-2026-*.diff`.

## Integration Points
Rust CI Dockerfiles use the installed `/musl-$TAG` tree as a target libc for building static musl Rust artifacts.

## Risks
Patch hunks are source-version-specific. The script reuses an existing source directory, so stale patched state can affect repeat local runs.

## Test/Build Signals
Signals are successful configure, build, install, and later Rust musl targets linking against `/musl-$TAG`.
