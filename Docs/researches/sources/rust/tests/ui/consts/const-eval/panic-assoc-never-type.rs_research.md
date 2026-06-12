# Research: sources/rust/tests/ui/consts/const-eval/panic-assoc-never-type.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `panic assoc never type`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `never_type`.

## Important APIs/Data Structures
- `struct PrintName` is declared in `struct PrintName;`.
- `impl` block exercises trait/type behavior through `impl PrintName {`.
- `const VOID` is declared in `const VOID: ! = panic!();`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- panic paths exercise const-eval or diagnostic behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `panic!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-fail`; `//@ dont-require-annotations: NOTE`; `#![feature(never_type)]`; `//~^ ERROR explicit panic`; `let _ = PrintName::VOID; //~ NOTE erroneous constant encountered`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
