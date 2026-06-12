# Research: sources/rust/tests/ui/const_prop/ice-issue-111353.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `ice issue 111353`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen. It enables unstable feature gate(s): `unsized_fn_params`.

## Important APIs/Data Structures
- `fn f` is declared in `pub fn f(mut x: [i32]) {`.

## Control Flow
- relies on type checking, const evaluation, and compiletest directives rather than a complex runtime path.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`; `#![crate_type = "lib"]`; `#![feature(unsized_fn_params)]`.
