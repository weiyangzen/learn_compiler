# Research: sources/rust/src/tools/clippy/tests/ui/boxed_local.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::borrowed_box`, `clippy::needless_pass_by_value`, `clippy::unused_unit`, `clippy::redundant_clone`, `clippy::match_single_binding`, `... (2 more)`. It contains 205 line(s) and 4 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `foo`, `bar`, `main`, `ok_box_trait`, `warn_call`, `warn_arg`, `nowarn_closure_arg`, `warn_rename_call`, `warn_notuse`, `warn_pass`, `nowarn_return`, `nowarn_move`, `nowarn_call`, `nowarn_pass`, `... (17 more)`
- structs: `A`, `PeekableSeekable`
- traits: `Z`, `Foo`, `definition`, `BoxedAction`, `MyTrait`, `mod`, `DefaultTraitImplTest`, `WarnTrait`
- type aliases: `Item`
- impl targets: `A`, `Foo`, `u64`, `Box<T>`
- lint attribute surface: `allow(clippy::borrowed_box, clippy::needless_pass_by_value, clippy::unused_unit, clippy::redundant_clone)`, `warn(clippy::boxed_local)`, `allow(missing_abi)`

## Control Flow
- `match` arm selection
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `super::A`
- FFI ABI declarations through `extern "C"`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::borrowed_box`, `clippy::needless_pass_by_value`, `clippy::unused_unit`, `clippy::redundant_clone`, `clippy::match_single_binding`, `clippy::needless_lifetimes`, `... (1 more)`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(
    clippy::borrowed_box,
    clippy::needless_pass_by_value,
    clippy::unused_unit,
    clippy::redundant_clone,
    clippy::match_single_binding,
    clippy::needless_lifetimes
)]`
- crate attribute `#![warn(clippy::boxed_local)]`
- 4 inline diagnostic expectation anchor(s)

