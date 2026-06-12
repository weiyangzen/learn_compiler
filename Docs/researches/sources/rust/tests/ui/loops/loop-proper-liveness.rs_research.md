# Research: sources/rust/tests/ui/loops/loop-proper-liveness.rs

## Purpose
Checks loop typing, reachability, control-flow, and diagnostic behavior for a compact loop-oriented regression case. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `loop proper liveness`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `test1`, `test2`, `test3`, `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `break` control flow, `continue` control flow, `return` paths.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=1.

## Source-Derived Notes
- Notable comments: In this test the outer 'a loop may terminate without `x` getting initialised. Although the | `x = loop { ... }` statement is reached, the value itself ends up never being computed and | thus leaving `x` uninit..
- Macro calls present: `println`.
