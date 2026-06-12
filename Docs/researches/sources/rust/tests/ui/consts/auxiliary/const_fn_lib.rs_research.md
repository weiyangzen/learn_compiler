# Research: sources/rust/tests/ui/consts/auxiliary/const_fn_lib.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn lib`. It is scoped to `sources/rust/tests/ui/consts/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines.

## Important APIs/Data Structures
- `fn foo` is declared in `pub const fn foo() -> usize { 22 }`.
- `fn bar` is declared in `pub const fn bar() -> fn() {`.
- `fn x` is declared in `fn x() {}`.
- `fn bar_inlined` is declared in `pub const fn bar_inlined() -> fn() {`.
- `fn bar_inlined_always` is declared in `pub const fn bar_inlined_always() -> fn() {`.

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

## Test/Build Signals
- Compiletest directives/annotations observed: `#![crate_type="rlib"]`; `#[inline]`; `#[inline(always)]`.
