# Research: sources/rust/tests/ui/consts/const-ptr-unique-rpass.rs

## Purpose
This Rust UI test covers constant pointer evaluation behavior for `const ptr unique rpass`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `ptr_internals, test`. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `const PTR` is declared in `const PTR: *mut u32 = Unique::dangling().as_ptr();`.
- `fn main` is declared in `pub fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `extern crate test`
- `use test::black_box as b;`
- `use std::ptr::Unique;`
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
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(ptr_internals, test)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
