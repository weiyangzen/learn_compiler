# Research: sources/rust/tests/ui/consts/const-eval/stable-metric/evade-deduplication-issue-118612.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `evade deduplication issue 118612`. It is scoped to `sources/rust/tests/ui/consts/const-eval/stable-metric` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const FOO` is declared in `const FOO: () = {`.
- `fn main` is declared in `fn main() {`.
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
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ compile-flags: -Z tiny-const-eval-limit -Z deduplicate-diagnostics=yes`; `#![allow(long_running_const_eval)]`; `//~^ WARN is taking a long time`; `//~| WARN is taking a long time`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
