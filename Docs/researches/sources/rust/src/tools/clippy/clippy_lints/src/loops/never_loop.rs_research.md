# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/never_loop.rs

## Purpose
This file implements `NEVER_LOOP`, detecting loops and iterator reductions whose bodies always diverge before a second iteration can occur.

## Important APIs/Data Structures
Public APIs are `check(cx, block, loop_id, span, for_loop)` and `check_iterator_reduction(cx, expr, recv, closure)`. The core analysis uses `NeverLoopResult` with states `MayContinueMainLoop`, `Diverging`, and `Normal`, plus helper combinators for sequencing and branching.

## Control Flow
`check` analyzes a loop block with `never_loop_block`. If all reachable paths diverge without continuing the main loop, it lints. For `for` loops it can suggest an `if let Some(pat) = iter.next()` form and remove break spans. `never_loop_expr` recursively models HIR expressions, including branches, matches, nested loops, labeled blocks, breaks, returns, `become`, inline assembly labels, and `!`-typed expressions. `todo!()` suppresses the lint by treating the loop as possibly continuing.

## Dependencies
It uses HIR traversal, `higher::ForLoop`, macro detection for `todo!`, snippet generation, `contains_return`, inline assembly structures, and closure-body type inspection for iterator reductions.

## Integration Points
`loops/mod.rs` calls this for for-loop bodies, plain loops, and iterator methods such as `for_each`, `all`, `any`, `fold`, `try_fold`, `reduce`, and `try_for_each`.

## Risks
Reachability analysis is approximate. Inline assembly labels, `todo!`, block-label breaks, and never-typed expressions are delicate cases. Suggestions for loops with labels or explicit break/continue are intentionally less applicable.

## Test/Build Signals
Coverage should include plain loops with immediate break/return, for loops over one wanted item, nested loops, labeled blocks, `todo!`, inline asm labels, never-returning expressions, and iterator reductions with diverging closures.
