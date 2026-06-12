# Research: sources/rust-clippy/clippy_lints/src/loops/manual_flatten.rs

## Purpose
This file implements `MANUAL_FLATTEN`, detecting for loops over `Option` or `Result` elements where the body immediately filters with `if let Some(...)` or `if let Ok(...)` and has no else branch.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, span, msrv)`. It uses `higher::IfLet`, `make_iterator_snippet`, `is_refutable`, and `is_local_used`. The lint identifies constructor variants through rustc lang items for `Option::Some` and `Result::Ok`.

## Control flow
The checker peels block wrappers from the body, then matches an `if let` whose matched expression is the loop item binding. It requires a single tuple-struct pattern for `Some` or `Ok`, ensures the original loop item is not reused inside the then body, checks the `ITER_FLATTEN` MSRV gate, and rejects refutable inner patterns. It then constructs a multipart suggestion to add `.flatten()` to the iterator, replace the loop pattern with the inner pattern, and replace the body with the then-block contents. It adds `.copied()` for nested reference cases that need it.

## Dependencies
The file depends on HIR pattern resolution, lang item variant detection, MSRV, source indentation utilities, comment detection, and type inspection for reference nesting.

## Integration points
`loops/mod.rs` calls this for every for loop. It shares `make_iterator_snippet` with other loop simplification lints so suggestions respect whether the original argument is already an iterator.

## Risks
Comments inside the body lower applicability. Macro-expanded arguments or bodies are skipped. Refutable inner patterns and later uses of the original loop item are rejected to preserve semantics.

## Test/build signals
Tests should cover `Option` and `Result`, nested references, non-refutable and refutable inner patterns, body comments, MSRV below `Iterator::flatten`, macro spans, and loop-item reuse after the `if let`.
