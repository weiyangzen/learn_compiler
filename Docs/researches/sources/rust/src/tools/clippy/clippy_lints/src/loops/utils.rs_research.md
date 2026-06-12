# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/utils.rs

## Purpose
This file provides shared helper logic for loop lints, especially explicit counter detection and iterator snippet construction.

## Important APIs/Data Structures
`IncrementVisitor` finds locals incremented exactly once by `+= 1` outside conditional/nested-loop contexts. `InitializeVisitor` verifies a counter was initialized before a target loop and not modified or used after it. `make_iterator_snippet(cx, arg, applicability)` produces the clean iterator expression used by suggestions.

## Control Flow
`IncrementVisitor` walks expressions, tracking variable states `Initial`, `IncrOnce`, and `DontWarn`; assignments, mutable borrows, repeated uses, conditionals, loops, and continues disqualify candidates. `InitializeVisitor` scans an enclosing body up to a target loop, records declaration/initialization, rejects later uses after the loop, and invalidates conditional or nested-loop initialization. `make_iterator_snippet` returns the argument itself if it already implements `Iterator`, converts borrowed iterable arguments to `.iter()`/`.iter_mut()`, otherwise falls back to `.into_iter()`.

## Dependencies
It depends on Rust HIR visitors, local-resolution helpers, type inspection (`has_iter_method`, `implements_trait`), diagnostic items, integer-constant utilities, and snippet suggestion APIs.

## Integration Points
`manual_memcpy.rs` imports `IncrementVisitor` and `InitializeVisitor` through `loops/mod.rs`. `manual_find`, `manual_flatten`, and `never_loop` use `make_iterator_snippet` for replacement suggestions.

## Risks
The visitor state machines are conservative and context-sensitive. Incorrect parent-expression assumptions or depth tracking can either miss valid counters or lint unsafe rewrites. Snippet generation must align with Rust's iterator and borrowing semantics.

## Test/Build Signals
Tests should exercise explicit counters initialized before loops, conditional increments, continues, nested loops, post-loop uses, borrowed iterables, mutable borrowed iterables, existing iterators, and non-iterable `IntoIterator` fallback.
