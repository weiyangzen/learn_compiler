# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/while_let_on_iterator.rs

## Purpose
This file implements `WHILE_LET_ON_ITERATOR`, suggesting `for` loops for `while let Some(x) = iter.next()` patterns when the iterator is not otherwise used in the body.

## Important APIs/Data Structures
The main API is `check(cx, expr)`. `IterExpr` captures the resolved path, accessed fields, and whether the iterator can be moved. Helpers include `try_parse_iter_expr`, field/path comparison functions, `uses_iter`, `needs_mutable_borrow`, and a local `make_iterator_snippet`.

## Control Flow
The check recognizes `while let` with a `Some` pattern and an `Iterator::next` call. It parses the iterator expression, rejects refutable loop variable patterns, and ensures the loop body does not use the iterator or overlapping parent/child fields. It decides whether to move the iterator directly or borrow it with `.by_ref()`/`&mut **iter` based on field access, move eligibility, mutable reference type, and uses after the loop. It then suggests a `for` loop prefix preserving labels.

## Dependencies
It relies on `higher::WhileLet`, `as_some_pattern`, diagnostic-item resolution, HIR visitor traversal, closure body usage checks, adjustment/deref metadata, field symbol comparison, and snippet utilities.

## Integration Points
`loops/mod.rs` calls this for every non-expanded expression. It is also related to `iter_next_loop.rs`, but handles `while let` rather than `for` over `next()`.

## Risks
Borrow/move correctness is subtle for fields, deref adjustments, nested loops, closures, and uses after the loop. The parser rejects expressions with possible side effects to avoid unsafe rewrites.

## Test/Build Signals
Tests should cover simple local iterators, `&mut` iterators, field iterators, post-loop reuse, iterator use inside body/closures, refutable `Some` patterns, labels, unsized deref adjustments, and nested loop contexts.
