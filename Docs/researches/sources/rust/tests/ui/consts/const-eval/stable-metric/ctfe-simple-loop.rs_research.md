# Research: sources/rust/tests/ui/consts/const-eval/stable-metric/ctfe-simple-loop.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ctfe simple loop`. It is scoped to `sources/rust/tests/ui/consts/const-eval/stable-metric` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `fn simple_loop` is declared in `const fn simple_loop(n: u32) -> u32 {`.
- `const X` is declared in `const X: u32 = simple_loop(19);`.
- `const Y` is declared in `const Y: u32 = simple_loop(35);`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ revisions: warn allow`; `//@ compile-flags: -Z tiny-const-eval-limit`; `#![cfg_attr(warn, warn(long_running_const_eval))]`; `#![cfg_attr(allow, allow(long_running_const_eval))]`; `//~^ WARN is taking a long time`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
