# Research: sources/rust/tests/ui/consts/const-eval/simple_with_undef.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `simple with undef`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const PARSE_BOOL` is declared in `const PARSE_BOOL: Option<&'static str> = None;`.
- `static FOO` is declared in `static FOO: (Option<&str>, u32) = (PARSE_BOOL, 42);`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- defines 1 static item(s).

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
