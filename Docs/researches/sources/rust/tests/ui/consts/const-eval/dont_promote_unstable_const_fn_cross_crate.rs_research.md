# Research: sources/rust/tests/ui/consts/const-eval/dont_promote_unstable_const_fn_cross_crate.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `dont promote unstable const fn cross crate`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `extern crate stability`
- `use stability::foo;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- It declares auxiliary build dependency/dependencies: `stability.rs`.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ aux-build:stability.rs`; `let _: &'static u32 = &foo(); //~ ERROR temporary value dropped while borrowed`; `let _x: &'static u32 = &foo(); //~ ERROR temporary value dropped while borrowed`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
