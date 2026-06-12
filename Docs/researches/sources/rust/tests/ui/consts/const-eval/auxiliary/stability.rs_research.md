# Research: sources/rust/tests/ui/consts/const-eval/auxiliary/stability.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `stability`. It is scoped to `sources/rust/tests/ui/consts/const-eval/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines. It enables unstable feature gate(s): `staged_api`.

## Important APIs/Data Structures
- `fn foo` is declared in `pub const fn foo() -> u32 {`.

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
- Compiletest directives/annotations observed: `#![crate_type = "rlib"]`; `#![stable(feature = "rust1", since = "1.0.0")]`; `#![feature(staged_api)]`; `#[stable(feature = "rust1", since = "1.0.0")]`; `#[rustc_const_unstable(feature = "foo", issue = "none")]`.
