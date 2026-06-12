# Research: sources/rust/tests/ui/consts/cast-discriminant-zst-enum.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `cast discriminant zst enum`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `enum Nums` is declared in `enum Nums {`.
- `const NEG_ONE_I8` is declared in `const NEG_ONE_I8: i8 = Nums::NegOne as i8;`.
- `const NEG_ONE_I16` is declared in `const NEG_ONE_I16: i16 = Nums::NegOne as i16;`.
- `const NEG_ONE_I32` is declared in `const NEG_ONE_I32: i32 = Nums::NegOne as i32;`.
- `const NEG_ONE_I64` is declared in `const NEG_ONE_I64: i64 = Nums::NegOne as i64;`.
- `const NEG_ONE_I128` is declared in `const NEG_ONE_I128: i128 = Nums::NegOne as i128;`.
- `fn test_as_arg` is declared in `fn test_as_arg(n: Nums) {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `use std::hint::black_box;`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#[derive(Copy, Clone)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
