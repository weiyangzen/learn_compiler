# Research: sources/rust/tests/ui/consts/const-eval/overflow_checks.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `overflow checks`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen. It enables unstable feature gate(s): `core_intrinsics`.

## Important APIs/Data Structures
- `const _` is declared in `const _: () = assert!(core::intrinsics::overflow_checks());`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 1 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`; `//@ compile-flags: -O -C overflow-checks=no`; `#![crate_type = "lib"]`; `#![feature(core_intrinsics)]`.
- Runtime or const-time assertions provide additional behavioral signal.
