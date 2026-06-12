# Research: sources/rust/tests/ui/consts/const-eval/duration_conversion.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `duration conversion`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `const _ONE_SECOND` is declared in `const _ONE_SECOND: Duration = Duration::from_nanos(1_000_000_000);`.
- `const _ONE_MILLISECOND` is declared in `const _ONE_MILLISECOND: Duration = Duration::from_nanos(1_000_000);`.
- `const _ONE_MICROSECOND` is declared in `const _ONE_MICROSECOND: Duration = Duration::from_nanos(1_000);`.
- `const _ONE_NANOSECOND` is declared in `const _ONE_NANOSECOND: Duration = Duration::from_nanos(1);`.
- `const _ONE` is declared in `const _ONE: usize = _ONE_SECOND.as_secs() as usize;`.
- `const _TWO` is declared in `const _TWO: usize = _ONE_MILLISECOND.subsec_millis() as usize;`.
- `const _THREE` is declared in `const _THREE: usize = _ONE_MICROSECOND.subsec_micros() as usize;`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 10 named const item(s).

## Dependencies
- `use std::time::Duration;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
