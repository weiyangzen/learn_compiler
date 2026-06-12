# Research: sources/rust/tests/ui/consts/auxiliary/promotable_const_fn_lib.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `promotable const fn lib`. It is scoped to `sources/rust/tests/ui/consts/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines. It enables unstable feature gate(s): `staged_api, rustc_attrs`.

## Important APIs/Data Structures
- `fn foo` is declared in `pub const fn foo() -> usize { 22 }`.
- `struct Foo` is declared in `pub struct Foo(usize);`.
- `impl` block exercises trait/type behavior through `impl Foo {`.

## Control Flow
- contains `const fn` definitions used by compile-time evaluation.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- This file is an auxiliary crate consumed by a sibling UI test rather than a standalone user-facing test.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(staged_api, rustc_attrs)]`; `#![stable(since="1.0.0", feature = "mep")]`; `#![crate_type="rlib"]`; `#[rustc_promotable]`; `#[stable(since="1.0.0", feature = "mep")]`; `#[rustc_const_stable(since="1.0.0", feature = "mep")]`; `#[inline]`; `#[rustc_const_stable(feature = "mep", since = "1.0.0")]`.
