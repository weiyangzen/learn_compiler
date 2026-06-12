# Research: sources/rust/tests/ui/consts/const-eval/const_panic_track_caller.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const panic track caller`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn a` is declared in `const fn a() -> u32 {`.
- `fn b` is declared in `const fn b() -> u32 {`.
- `fn c` is declared in `const fn c() -> u32 {`.
- `const X` is declared in `const X: u32 = c();`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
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
- Compiletest directives/annotations observed: `#![allow(non_fmt_panics)]`; `#![crate_type = "lib"]`; `#[track_caller]`; `b() //~ NOTE inside `c``; `//~^ NOTE the failure occurred here`; `//~^ NOTE failed inside this call`; `//~| ERROR hey`.
- Inline diagnostic annotations are part of the pass/fail signal.
