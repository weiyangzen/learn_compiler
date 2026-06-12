# Research: sources/rust/tests/ui/const_prop/ice-assert-fail-div-by-zero.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `ice assert fail div by zero`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `struct Fixed64` is declared in `pub struct Fixed64(i64);`.
- `fn div` is declared in `pub const fn div(f: Fixed64) {`.

## Control Flow
- contains `const fn` definitions used by compile-time evaluation.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ compile-flags: --crate-type lib --emit=mir,link`; `#![warn(unconditional_panic)]`; `f.0 / 0; //~ WARN will panic at runtime`.
- Inline diagnostic annotations are part of the pass/fail signal.
