# Research: sources/rust/library/std/src/prelude/mod.rs

## Purpose

`prelude/mod.rs` documents and organizes the Rust standard prelude modules. It defines edition-specific prelude modules and explains which traits, types, functions, and macros are automatically imported for each Rust edition.

## Important APIs/Data Structures

- `pub mod v1;` exposes the base prelude implementation.
- `rust_2015` and `rust_2018` re-export `v1`.
- `rust_2021` re-exports `v1`, `core::prelude::rust_2021`, and explicitly re-exports `super::v1::panic`.
- `rust_2024` re-exports `v1`, `core::prelude::rust_2024`, and explicitly re-exports `super::v1::panic`.
- Hidden unstable `rust_future` re-exports `v1`, `core::prelude::rust_future`, and the `std` panic macro.

## Control Flow

There is no runtime control flow. Compilation and name resolution select the edition-appropriate module. Older editions receive `v1`; newer editions layer core edition additions over `v1`, then explicitly restore the `std` panic macro so `panic!` resolves to the standard-library variant rather than the core one.

## Dependencies

The module depends on `prelude/v1.rs` for the shared std prelude surface and on edition-specific `core::prelude` modules for newer core additions. Its documentation links across many standard modules but the code itself is only re-export wiring.

## Integration Points

The compiler uses these edition modules for automatic imports. This file is the bridge between `std`'s base prelude and core's edition-specific additions. The explicit `panic` re-export integrates with `std::panic` and prevents edition preludes from accidentally selecting the core panic macro where `std` behavior is required.

## Risks

Prelude changes have very broad name-resolution impact. Adding, removing, or reordering re-exports can change ambiguity, shadowing, rustdoc output, or edition compatibility. The panic macro override is especially sensitive because `core` and `std` panic macros differ. The file intentionally disables formatting because order is part of the maintained surface.

## Test/Build Signals

Signals include compiler and rustdoc tests for edition prelude contents, macro resolution tests for `panic!`, compatibility tests for Rust 2015/2018/2021/2024 automatic imports, and feature-gated tests for the hidden future prelude. Documentation tests should continue to show the expected edition-specific item lists.
