# Research: sources/rust/tests/ui/consts/const-eval/const-eval-query-stack.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const eval query stack`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const X` is declared in `const X: i32 = 1 / 0; //~ERROR attempt to divide `1_i32` by zero`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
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
- Compiletest directives/annotations observed: `//@ compile-flags: -Ztreat-err-as-bug=1`; `//@ failure-status: 101`; `//@ rustc-env:RUST_BACKTRACE=1`; `//@ normalize-stderr: "\nerror: .*unexpectedly panicked.*\n\n" -> ""`; `//@ normalize-stderr: "note: we would appreciate a bug report.*\n\n" -> ""`; `//@ normalize-stderr: "note: compiler flags.*\n\n" -> ""`; `//@ normalize-stderr: "note: rustc.*running on.*\n\n" -> ""`; `//@ normalize-stderr: "thread.*panicked.*:\n.*\n" -> ""`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
