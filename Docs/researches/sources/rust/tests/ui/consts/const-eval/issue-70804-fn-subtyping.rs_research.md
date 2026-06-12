# Research: sources/rust/tests/ui/consts/const-eval/issue-70804-fn-subtyping.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `issue 70804 fn subtyping`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `fn nested` is declared in `const fn nested(x: (for<'a> fn(&'a ()), String)) -> (fn(&'static ()), String) {`.
- `const TEST` is declared in `pub const TEST: (fn(&'static ()), String) = nested((|_x| (), String::new()));`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
