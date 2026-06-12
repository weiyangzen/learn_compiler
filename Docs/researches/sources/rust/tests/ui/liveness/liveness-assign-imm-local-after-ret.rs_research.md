# Research: sources/rust/tests/ui/liveness/liveness-assign-imm-local-after-ret.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. The source is expected to compile and run successfully. The filename topic is `liveness assign imm local after ret`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `test`, `main`; lint attributes `allow(unreachable_code)`, `allow(dead_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `return` paths.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
The main risk is losing the narrow regression shape by making the small fixture more idiomatic.

## Test/Build Signals
directives: run-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unreachable_code`, `dead_code`.
