# Research: sources/rust/tests/ui/consts/const-endianess.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const endianess`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `test`. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `const BE_U32` is declared in `const BE_U32: u32 = 55u32.to_be();`.
- `const LE_U32` is declared in `const LE_U32: u32 = 55u32.to_le();`.
- `fn main` is declared in `fn main() {`.
- `const BE_U128` is declared in `const BE_U128: u128 = 999999u128.to_be();`.
- `const LE_I128` is declared in `const LE_I128: i128 = (-999999i128).to_le();`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `extern crate test`
- `use test::black_box as b;`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(test)]`; `#[cfg(not(target_os = "emscripten"))]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
