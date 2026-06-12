# Research: sources/rust/tests/ui/consts/const-bitshift-rhs-inference.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const bitshift rhs inference`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `const RHS` is declared in `const RHS: u8 = 8;`.
- `const IRHS` is declared in `const IRHS: i8 = 8;`.
- `const RHS16` is declared in `const RHS16: u16 = 8;`.
- `const IRHS16` is declared in `const IRHS16: i16 = 8;`.
- `const RHS32` is declared in `const RHS32: u32 = 8;`.
- `const IRHS32` is declared in `const IRHS32: i32 = 8;`.
- `const RHS64` is declared in `const RHS64: u64 = 8;`.
- `const IRHS64` is declared in `const IRHS64: i64 = 8;`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 10 named const item(s).

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
