# Research: sources/rust/tests/ui/liveness/liveness-upvars.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `liveness upvars`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `unintentional_copy_one`, `unintentional_copy_two`, `f`, `nested`, `g`, `h`, `yield_now`, `async_coroutine`, `coroutine`, `panics`; lint attributes `warn(unused)`, `allow(unreachable_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `if`/`else` branches, `return` paths, `async` functions/blocks.

## Dependencies
imports `std::panic::{AssertUnwindSafe, catch_unwind, resume_unwind}`; feature gates or feature-like attributes `coroutines`, `stmt_expr_attributes`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: edition:2018; check-pass. inline diagnostics: WARN=24. edition-sensitive: edition:2018.

## Source-Derived Notes
- Notable comments: Captured by value, but variable is dead on entry. | Read and written to, but never actually used. | Value is read by closure itself on later invocations..
- Lint/topic tokens seen in source: `unused`, `unreachable_code`.
- Macro calls present: `dbg`, `println`, `todo`.
