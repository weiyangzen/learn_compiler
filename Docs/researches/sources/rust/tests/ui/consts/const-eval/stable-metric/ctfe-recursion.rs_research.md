# Research: sources/rust/tests/ui/consts/const-eval/stable-metric/ctfe-recursion.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ctfe recursion`. It is scoped to `sources/rust/tests/ui/consts/const-eval/stable-metric` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn recurse` is declared in `const fn recurse(n: u32) -> u32 {`.
- `const X` is declared in `const X: u32 = recurse(19);`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-fail`; `//@ compile-flags: -Z tiny-const-eval-limit`; `#[rustfmt::skip]`; `recurse(n - 1) //~ ERROR is taking a long time`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
