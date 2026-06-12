# Research: sources/rust/tests/ui/consts/const-eval/const-eval-span.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const eval span`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct S` is declared in `struct S(i32);`.
- `const CONSTANT` is declared in `const CONSTANT: S = S(0);`.
- `enum E` is declared in `enum E {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR: mismatched types`; `//~| NOTE: expected `isize`, found `S``; `//~| NOTE: enum variant discriminant`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
