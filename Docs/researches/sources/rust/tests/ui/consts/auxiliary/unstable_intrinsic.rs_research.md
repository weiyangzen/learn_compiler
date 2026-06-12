# Research: sources/rust/tests/ui/consts/auxiliary/unstable_intrinsic.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `unstable intrinsic`. It is scoped to `sources/rust/tests/ui/consts/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines. It enables unstable feature gate(s): `staged_api, rustc_attrs, intrinsics`.

## Important APIs/Data Structures
- `fn size_of_val` is declared in `pub const unsafe fn size_of_val<T>(x: *const T) -> usize;`.
- `fn align_of_val` is declared in `pub const unsafe fn align_of_val<T>(x: *const T) -> usize;`.

## Control Flow
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- This file is an auxiliary crate consumed by a sibling UI test rather than a standalone user-facing test.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(staged_api, rustc_attrs, intrinsics)]`; `#![stable(since="1.0.0", feature = "stable")]`; `#[unstable(feature = "unstable", issue = "42")]`; `#[rustc_intrinsic]`; `#[rustc_const_unstable(feature = "unstable", issue = "42")]`.
