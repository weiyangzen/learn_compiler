# Research: sources/rust/compiler/rustc_sanitizers/src/lib.rs

## Purpose

`lib.rs` is the root of the `rustc_sanitizers` crate. It defines the crate-level documentation and exposes sanitizer support modules.

## Important APIs and Data Structures

- `pub mod cfi` exposes LLVM CFI support and CFI type metadata identifiers.
- `pub mod kcfi` exposes LLVM KCFI support and 32-bit KCFI type identifiers.
- The tidy alphabetical comments mark the module section for repository tidy tooling.

## Control Flow

There is no runtime control flow in this root file. It makes the `cfi` and `kcfi` submodules visible to downstream compiler crates.

## Dependencies

The root file itself has no direct imports. Its public modules pull in the dependencies listed in `rustc_sanitizers/Cargo.toml`, including `rustc_middle`, `rustc_target`, `rustc_abi`, `rustc_trait_selection`, `bitflags`, and `twox-hash`.

## Integration Points

Downstream compiler code imports sanitizer APIs through this crate root, such as `rustc_sanitizers::cfi` or `rustc_sanitizers::kcfi`. The module layout separates string-based LLVM CFI metadata from hashed KCFI metadata while allowing both to share implementation internals.

## Risks

The file is small, but removing or renaming modules changes the public crate surface. Adding modules must respect tidy ordering if the repository enforces the alphabetical markers.

## Test and Build Signals

The main signal is successful compilation of `rustc_sanitizers` and downstream compiler crates that import `cfi` or `kcfi`. Functional sanitizer behavior is validated in the submodules' codegen and type-id tests.
