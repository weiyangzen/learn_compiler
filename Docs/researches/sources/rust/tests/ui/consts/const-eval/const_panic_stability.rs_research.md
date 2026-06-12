# Research: sources/rust/tests/ui/consts/const-eval/const_panic_stability.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const panic stability`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `staged_api`.

## Important APIs/Data Structures
- `fn foo` is declared in `const fn foo() {`.

## Control Flow
- contains `const fn` definitions used by compile-time evaluation.
- runtime assertions in `main` validate the successfully compiled value path.
- panic paths exercise const-eval or diagnostic behavior.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `panic!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ revisions: e2018 e2021`; `//@[e2018] edition:2018`; `//@[e2021] edition:2021`; `//@[e2018] check-pass`; `#![crate_type = "lib"]`; `#![stable(feature = "foo", since = "1.0.0")]`; `#![feature(staged_api)]`; `#[stable(feature = "foo", since = "1.0.0")]`.
- Runtime or const-time assertions provide additional behavioral signal.
