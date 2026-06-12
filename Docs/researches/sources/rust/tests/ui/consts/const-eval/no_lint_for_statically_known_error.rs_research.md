# Research: sources/rust/tests/ui/consts/const-eval/no_lint_for_statically_known_error.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `no lint for statically known error`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const X` is declared in `const X: u32 = 5;`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).

## Dependencies
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![deny(warnings)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
