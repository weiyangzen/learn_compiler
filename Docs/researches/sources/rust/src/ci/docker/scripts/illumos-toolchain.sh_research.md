# Research: sources/rust/src/ci/docker/scripts/illumos-toolchain.sh

## Purpose
This script builds an illumos cross toolchain in phases for Rust CI.

## Important APIs/Data Structures
Inputs are `ARCH` and `PHASE`. For `x86_64`, it sets `SYSROOT_MACH=i386` and `BUILD_TARGET=x86_64-pc-solaris2.10`. Pinned components are GCC 8.4.0, an illumos sysroot tarball, and binutils 2.40 with SHA-256 checks.

## Control Flow
The `sysroot` phase downloads and extracts the sysroot. The `binutils` phase builds target-prefixed GNU binutils. The `gcc` phase builds a static, TLS-enabled GCC with the sysroot, then symlinks `$ARCH-illumos-*` tools into `/usr/local/bin`.

## Dependencies
It depends on `/tmp/shared.sh` for verified downloads, GNU build tools, Make, network access, and writable `/opt/illumos`.

## Integration Points
Docker image recipes call phases separately. Later Rust illumos builders find the compiler wrappers through `/usr/local/bin`.

## Risks
Only `x86_64` is accepted. GCC version changes are risky because TLS support in libstdc++ is explicitly called out as fragile.

## Test/Build Signals
Signals are verified archive hashes, installed sysroot, target binutils, target GCC, and Rust standard library builds for illumos.
