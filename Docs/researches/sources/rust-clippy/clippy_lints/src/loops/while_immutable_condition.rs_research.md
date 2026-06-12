# Research: sources/rust-clippy/clippy_lints/src/loops/while_immutable_condition.rs

## Purpose
This submodule implements `WHILE_IMMUTABLE_CONDITION`, detecting while loops whose condition variables are not mutated in either the condition or the loop body, which can make the loop infinite or never run.

## Important APIs/data structures
The entry point is `check(cx, cond, expr)`. `VarCollectorVisitor` collects local variables and mutable static definitions used in the condition, stopping analysis when function or method calls are present. `HasBreakOrReturnVisitor` records whether the body contains an explicit break or return.

## Control flow
The checker first skips pure constant conditions. It collects variables used in the condition; if collection hits a call, it returns to avoid unknown side effects. It then queries `mutated_variables` for the loop body and condition. If none of the condition variables are mutated and no mutable static appears in the condition, it emits the lint. Additional notes are added when the body contains breaks or returns, including a suggestion to rewrite as `if cond { loop { } }`.

## Dependencies
The file depends on constant evaluation, Clippy mutation analysis, HIR visitors, local and static resolution, `DefIdMap`, and diagnostics with notes.

## Integration points
`loops/mod.rs` invokes this for every while loop. It complements `infinite_loop`, which focuses on `loop {}` expressions rather than while-loop conditions.

## Risks
The visitor stops on calls because they may mutate global state or condition variables indirectly. Closure and upvar behavior can cause known false negatives. Mutable statics suppress the lint because they may change externally.

## Test/build signals
Tests should cover immutable locals, mutated locals in body and condition, constant conditions, function calls in conditions, mutable statics, breaks and returns in the body, closures/upvars, and macro-expanded conditions.
