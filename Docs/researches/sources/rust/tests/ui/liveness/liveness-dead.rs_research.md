# Research: sources/rust/tests/ui/liveness/liveness-dead.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `liveness dead`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `main`; lint attributes `allow(dead_code)`, `deny(unused_assignments)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `while` loops, `continue` control flow.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
inline diagnostics: ERROR=4.

## Source-Derived Notes
- Notable comments: #22630.
- Lint/topic tokens seen in source: `unused`, `dead_code`, `unused_assignments`.
