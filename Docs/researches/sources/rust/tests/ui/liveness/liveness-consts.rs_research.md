# Research: sources/rust/tests/ui/liveness/liveness-consts.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `liveness consts`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `f`, `main`; enums `E`; traits `T`; consts `B`, `T`; statics `A`; 1 impl block(s); lint attributes `warn(unused)`, `allow(unreachable_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `while` loops, `for` loops, `break` control flow.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
directives: check-pass. inline diagnostics: WARN=10.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`, `unreachable_code`.
