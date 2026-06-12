# Research: sources/rust/tests/ui/consts/const-eval/const_panic-normalize-tabs-115498.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const panic normalize tabs 115498`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct Bug` is declared in `struct Bug([u8; panic!{"\t"}]);`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- panic paths exercise const-eval or diagnostic behavior.

## Dependencies
- uses macro invocation `panic!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![crate_type = "lib"]`; `//~^ ERROR evaluation panicked`; `//~| NOTE: in this expansion of panic!`.
- Inline diagnostic annotations are part of the pass/fail signal.
