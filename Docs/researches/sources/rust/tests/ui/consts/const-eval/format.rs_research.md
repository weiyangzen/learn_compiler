# Research: sources/rust/tests/ui/consts/const-eval/format.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `format`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn failure` is declared in `const fn failure() {`.
- `fn print` is declared in `const fn print() {`.
- `fn format_args` is declared in `const fn format_args() {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- panic paths exercise const-eval or diagnostic behavior.

## Dependencies
- uses macro invocation `format_args!`.
- uses macro invocation `panic!`.
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR cannot call non-const formatting macro in constant functions`; `//~| ERROR cannot call non-const function `std::io::_print` in constant functions`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
