# Research: sources/rust/tests/ui/consts/const-int-sign-rpass.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const int sign rpass`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `const NEGATIVE_A` is declared in `const NEGATIVE_A: bool = (-10i32).is_negative();`.
- `const NEGATIVE_B` is declared in `const NEGATIVE_B: bool = 10i32.is_negative();`.
- `const POSITIVE_A` is declared in `const POSITIVE_A: bool = (-10i32).is_positive();`.
- `const POSITIVE_B` is declared in `const POSITIVE_B: bool = 10i32.is_positive();`.
- `const SIGNUM_POS` is declared in `const SIGNUM_POS: i32 = 10i32.signum();`.
- `const SIGNUM_NIL` is declared in `const SIGNUM_NIL: i32 = 0i32.signum();`.
- `const SIGNUM_NEG` is declared in `const SIGNUM_NEG: i32 = (-42i32).signum();`.
- `const ABS_A` is declared in `const ABS_A: i32 = 10i32.abs();`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 9 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
