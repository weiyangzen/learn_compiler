# Research: sources/rust/tests/ui/liveness/liveness-assign/liveness-assign-imm-local-with-drop.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `liveness assign imm local with drop`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `test`, `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
inline diagnostics: ERROR=1, HELP=1, NOTE=2, SUGGESTION=1.

## Source-Derived Notes
- The file is intentionally compact; its path, attributes, and compiletest directives carry most of the test intent.
