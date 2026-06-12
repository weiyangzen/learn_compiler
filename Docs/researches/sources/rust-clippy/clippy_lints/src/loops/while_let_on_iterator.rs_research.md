# Research: sources/rust-clippy/clippy_lints/src/loops/while_let_on_iterator.rs

## Purpose
This submodule implements `WHILE_LET_ON_ITERATOR`, suggesting a `for` loop for `while let Some(x) = iter.next()` when the iterator is not otherwise used in the loop body.

## Important APIs/data structures
The entry point is `check(cx, expr)`. `IterExpr` records the resolved base path, field chain, and whether the iterator can be moved. Helpers parse iterator expressions, compare field/path relationships, detect uses of the iterator, determine whether a mutable borrow is required, and build the final iterator snippet.

## Control flow
The checker parses a `while let` expression, requires a `Some` pattern, verifies the matched expression is `Iterator::next`, parses the iterator receiver without side effects, and rejects loops where the body uses the same iterator or related field/parent expression. It then validates that the loop variable pattern is irrefutable for a for loop. The suggestion either moves the iterator directly or uses `.by_ref()`/`&mut **iter` when the iterator is a field, cannot move, is already a mutable reference, or is used after the loop.

## Dependencies
The file depends on `higher::WhileLet`, `as_some_pattern`, type-based method resolution, HIR visitors with body traversal, adjustment analysis, field/path resolution, `is_res_used`, and source snippets.

## Integration points
`loops/mod.rs` calls this on every expression rather than only in the while-loop branch, letting the checker recognize its own higher-level pattern. It preserves loop labels in suggested `for` syntax.

## Risks
Iterator receiver analysis is complex around fields, deref, indexing, nested loops, closures, and after-loop use. The checker rejects side-effecting receiver expressions and refutable patterns to avoid invalid rewrites. Borrow choice must preserve later iterator usability.

## Test/build signals
Tests should cover local iterators, iterator fields, deref and unsized targets, iterator use inside the body, use after the loop, nested loops and closures, refutable patterns, labels, `.by_ref()` suggestions, and macro spans.
