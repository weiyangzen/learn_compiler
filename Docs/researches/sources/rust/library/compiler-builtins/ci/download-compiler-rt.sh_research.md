# Research: sources/rust/library/compiler-builtins/ci/download-compiler-rt.sh

## Purpose
This script downloads the Rust-pinned LLVM compiler-rt source subtree needed to build C runtime intrinsics.

## Important APIs/Data Structures
The key variable is `rust_llvm_version=20.1-2025-02-13`. The downloaded archive is saved as `code.tar.gz` and extracted with only the `compiler-rt` subtree.

## Control Flow
With `set -eux`, the script uses `curl -L --retry 3` to fetch the rust-lang LLVM project tarball and then runs `tar xzf ... --strip-components 1` to place `compiler-rt` in the current working tree.

## Dependencies
It depends on `curl`, `tar`, network access to GitHub, and a caller that later sets or uses `RUST_COMPILER_RT_ROOT`.

## Integration Points
`compiler-builtins/build.rs` panics when feature `c` needs compiler-rt sources and `RUST_COMPILER_RT_ROOT` is missing. CI/docker workflows use this script to prepare those sources.

## Risks
The pinned version must stay compatible with the Rust toolchain and source file names expected by `build.rs`. Partial downloads or GitHub availability issues break C-backed builds.

## Test/Build Signals
Successful completion leaves a `compiler-rt` directory. Build failures later mention missing `RUST_COMPILER_RT_ROOT` or missing source paths if this step is skipped or stale.
