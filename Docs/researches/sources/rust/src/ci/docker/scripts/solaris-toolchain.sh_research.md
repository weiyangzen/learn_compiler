# Research: sources/rust/src/ci/docker/scripts/solaris-toolchain.sh

## Purpose
This script builds Solaris cross toolchains in phases for Rust CI, supporting x86_64 and sparcv9.

## Important APIs/Data Structures
Inputs are `ARCH` and `PHASE`. It sets `BUILD_TARGET=$ARCH-pc-solaris2.11`, arch-specific sysroot tarballs, GCC 8.4.0, and binutils 2.44. Prefixes live under `/opt/solaris/$ARCH`.

## Control Flow
The `sysroot` phase downloads a verified Solaris sysroot. The `binutils` phase downloads binutils, applies a local patch for a Rust issue, configures and installs target-prefixed tools. The `gcc` phase builds static TLS-enabled GCC and symlinks `$ARCH-solaris-*` tools into `/usr/local/bin`.

## Dependencies
It depends on `/tmp/shared.sh`, GNU build tools, patch utilities, verified Rust CI mirror tarballs, and writable `/opt/solaris`.

## Integration Points
Solaris dist builders consume the sysroot, binutils, GCC, and `/usr/local/bin` symlinks to build Rust standard libraries and artifacts.

## Risks
The inline binutils patch is version-specific. GCC version changes need TLS validation. Sysroot checksums and archive names must stay aligned with mirrors.

## Test/Build Signals
Signals are successful phase completion, installed target tools, and downstream `dist-x86_64-solaris` or `dist-sparcv9-solaris` builds.
