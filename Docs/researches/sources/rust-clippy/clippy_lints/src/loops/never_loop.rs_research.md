# Research: sources/rust-clippy/clippy_lints/src/loops/never_loop.rs

## Purpose
This file implements `NEVER_LOOP`, detecting loops and iterator reductions whose reachable control flow can never continue to a second iteration.

## Important APIs/data structures
The entry point for loops is `check(cx, block, loop_id, span, for_loop)`. Iterator methods use `check_iterator_reduction`. `NeverLoopResult` models whether analysis found a main-loop continue, diverging control flow, or normal continuation. Helper combinators `combine_seq`, `combine_seq_many`, `combine_branches`, and `absorb_break` merge results. Local block-label reachability is tracked as `(HirId, bool)` pairs.

## Control flow
`check` analyzes the loop body with `never_loop_block`. If all reachable paths diverge without continuing the main loop, it emits the lint. For for loops, it can suggest replacing the loop header with `if let Some(pat) = iter.next()` and remove break spans when safe. `never_loop_expr` recursively models HIR expression forms, including blocks, matches, ifs, loops, `break`, `continue`, `return`, `become`, inline asm labels, let-else, never-typed expressions, and `todo!()` macro suppression. `check_iterator_reduction` flags iterator methods whose closure body always diverges without a return.

## Dependencies
The module depends on HIR expression modeling, macro root detection, source snippets, `make_iterator_snippet`, visitor helpers that avoid closures, and type checking for never expressions.

## Integration points
`loops/mod.rs` calls this for for-loop bodies, explicit `loop` expressions, and iterator reductions such as `for_each`, `any`, `fold`, `try_fold`, and `reduce`.

## Risks
The file encodes a partial control-flow analysis over HIR, so unusual constructs may require conservative downgrades. Inline asm labels, labeled blocks, `todo!()`, closures, and never-typed expressions all have special handling to avoid false positives or bad suggestions.

## Test/build signals
Tests should cover break, continue, return, nested loops, labeled blocks, let-else, matches, if branches, never-returning expressions, `todo!()`, inline asm labels, for-loop replacement suggestions, iterator reductions, and applicability downgrades.
