# Research: sources/rust/src/ci/docker/scripts/freebsd-toolchain.sh

## Purpose
This script constructs a FreeBSD cross-compilation environment for Rust CI by building binutils and installing a FreeBSD sysroot.

## Important APIs/Data Structures
Inputs are `$1` architecture, `binutils_version=2.40`, `freebsd_version=14.4`, `freebsd_date=2026-03-10`, `triple=$arch-unknown-freebsd14`, and `sysroot=/usr/local/$triple`.

## Control Flow
It builds binutils for the FreeBSD target, maps Rust architectures to FreeBSD release archive names, extracts selected headers and libraries from a mirrored `base.txz`, then writes Clang and Clang++ wrapper scripts that inject `--sysroot`, `--prefix`, and `--target`.

## Dependencies
It depends on curl, tar with xz support, configure/Make, a host compiler, Clang, and Rust CI mirror artifacts.

## Integration Points
Rust FreeBSD dist builders use the sysroot and wrapper compilers for standard library and tool builds.

## Risks
Library selection is intentionally minimal and may miss new link dependencies. The wrapper assumes Clang can perform the final cross compilation better than local binutils.

## Test/Build Signals
Signals include installed target binutils, populated sysroot headers/libs, executable wrapper compilers, and successful FreeBSD target Rust builds.
