# Research: sources/rust/tests/ui/consts/const-eval/size-of-t.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `size of t`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn foo` is declared in `fn foo<T>() {`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- `use std::mem::size_of;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR generic parameters may not be used in const operations`; `//~| NOTE cannot perform const operation`; `//~| NOTE type parameters may not be used in const expressions`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
