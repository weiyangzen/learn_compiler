# Research: sources/rust/tests/ui/consts/const-eval/promote-static.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `promote static`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `static NONE` is declared in `static NONE: Option<String> = None;`.
- `static NONE_REF_REF` is declared in `static NONE_REF_REF: &&Option<String> = {`.
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 static item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
