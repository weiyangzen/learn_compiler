# Research: sources/rust/tests/ui/consts/const-ptr-nonnull-rpass.rs

## Purpose
This Rust UI test covers constant pointer evaluation behavior for `const ptr nonnull rpass`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `test`. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `const DANGLING` is declared in `const DANGLING: NonNull<u32> = NonNull::dangling();`.
- `const CASTED` is declared in `const CASTED: NonNull<u32> = NonNull::cast(NonNull::<i32>::dangling());`.
- `fn main` is declared in `pub fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `extern crate test`
- `use test::black_box as b;`
- `use std::ptr::NonNull;`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(test)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
