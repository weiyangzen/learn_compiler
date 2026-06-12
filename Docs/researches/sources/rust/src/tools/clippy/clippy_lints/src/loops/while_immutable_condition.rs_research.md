# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/while_immutable_condition.rs

## Purpose
This file implements `WHILE_IMMUTABLE_CONDITION`, warning when variables used in a `while` condition are not mutated in either the condition or body, which can lead to an infinite or never-running loop.

## Important APIs/Data Structures
The entry point is `check(cx, cond, expr)`. `VarCollectorVisitor` collects local variables and mutable/static definitions used by the condition, stopping on function or method calls. `HasBreakOrReturnVisitor` detects exits in the loop body for diagnostic notes.

## Control Flow
The check skips pure constant conditions. It collects condition variables, obtains mutated variables from the loop body and condition via `mutated_variables`, and returns if mutation data is unavailable. If no condition variable is mutated and no mutable static is used, it emits a lint, adding extra notes when the body contains a `break` or `return`.

## Dependencies
It depends on constant evaluation, mutation analysis from `clippy_utils::usage`, HIR visitors, local/static resolution, and diagnostics.

## Integration Points
Called from `loops/mod.rs` for `higher::While` expressions. It complements `infinite_loop.rs`, which targets plain `loop`.

## Risks
The visitor stops at calls to avoid unknown side effects, causing false negatives. Upvar handling in closures is documented as a known limitation. Mutable statics suppress the lint because external mutation is possible.

## Test/Build Signals
Tests should cover immutable locals, locals mutated in body/condition, constant `while false`, function calls in conditions, mutable statics, closures/upvars, and bodies with break/return notes.
