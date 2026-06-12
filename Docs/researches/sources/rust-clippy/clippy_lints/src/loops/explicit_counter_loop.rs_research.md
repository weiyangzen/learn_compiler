# Research: sources/rust-clippy/clippy_lints/src/loops/explicit_counter_loop.rs

## Purpose
This submodule implements `EXPLICIT_COUNTER_LOOP`, detecting for loops that manually increment a counter once per iteration instead of using iterator combinators.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, expr, label)`. It relies on shared `IncrementVisitor` and `InitializeVisitor` from `loops/utils.rs` to find exactly-once increments in the loop body and matching initialization before the loop. It uses `make_iterator_snippet` to construct a replacement iterator expression.

## Control flow
The checker walks the body to find incremented candidates, finds the enclosing block, and for each candidate verifies initialization before the loop and integral initializer type. It then emits suggestions. Zero-based `usize` counters can become `.enumerate()`. Nonzero or non-usize counters use `(initializer..).zip(iter)`. A special case for unused loop item patterns over `0..n` suggests `(initializer..).take(n)`.

## Dependencies
The file depends on Clippy source snippets, `Sugg` range construction, integer constant helpers, type inspection for signed and unsigned integers, and HIR block traversal.

## Integration points
`loops/mod.rs` calls this after `manual_memcpy`, `manual_slice_fill`, and `needless_range_loop` to avoid overlapping suggestions. It preserves loop labels in replacement text.

## Risks
The visitors are conservative around conditionals, nested loops, post-loop use, and multiple mutations. Suggestions with typed integer suffixes are only added when the initializer is an untyped literal. Nontrivial patterns can lead to `MaybeIncorrect` applicability.

## Test/build signals
Tests should cover zero and nonzero counters, typed counters, labels, unused patterns, range loops, counters used after the loop, conditional increments, multiple increments, mutable borrows of counters, and suggestion applicability.
