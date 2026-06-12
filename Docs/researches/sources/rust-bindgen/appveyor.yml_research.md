# Research: sources/rust-bindgen/appveyor.yml

## Purpose
Defines Windows CI coverage for rust-bindgen across GNU/MSVC targets, LLVM 9 and 16, stable/nightly Rust, and x86/x64 platforms.

## Important APIs/Data Structures
Important matrix variables are `TARGET`, `LLVM_VERSION`, `BINDGEN_FEATURES`, `RUST_CHANNEL`, `PLATFORM`, `RUST_PLATFORM`, and `MINGW_BITS`.

## Control Flow
AppVeyor expands the matrix, installs Rust for the selected Windows host triple, installs LLVM either via MSYS2 packages for GNU or the upstream installer for MSVC, then runs `ci/test.bat` for MSVC or `ci/test.sh` for GNU.

## Dependencies
Depends on rustup-init, AppVeyor download retry helpers, MSYS2/pacman for GNU LLVM, LLVM Windows installers for MSVC, and the listed CI scripts.

## Integration Points
Complements GitHub Actions by preserving Windows-specific bindgen coverage, especially libclang discovery and ABI differences.

## Risks
External LLVM URLs and MSYS2 package names can break over time; x86/x64 environment derivation is batch-file sensitive; GNU and MSVC paths differ enough that failures may only appear in one branch.

## Test/Build Signals
AppVeyor build success across all matrix entries is the signal; local analogs are running `ci/test.bat` under MSVC and `ci/test.sh` under an MSYS2 GNU environment with matching `BINDGEN_FEATURES`.
