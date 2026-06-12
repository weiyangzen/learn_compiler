# Research: sources/rust-clippy/clippy_lints/src/loops/utils.rs

## Purpose
This file contains shared helper visitors and snippet construction used by several loop lints, especially explicit counter and manual memcpy checks.

## Important APIs/data structures
`IncrementVisitor` finds locals incremented exactly once by `+= 1` in a loop body. `InitializeVisitor` verifies that such a local is declared or initialized before the target loop and not modified or used afterward. Internal enums `IncrementVisitorVarState` and `InitializeVisitorState` track conservative state transitions. `make_iterator_snippet` builds an idiomatic iterator expression for a for-loop argument.

## Control flow
`IncrementVisitor` walks expressions, records local uses, marks a variable as a candidate only for a top-level `+= 1`, and invalidates it on multiple uses, assignments, mutable borrows, conditionals, nested loops, or continues. `InitializeVisitor` walks the enclosing block until the loop, recognizes declarations and assignments for the target variable, invalidates conditional or nested-loop initialization, and invalidates any use after the loop. `make_iterator_snippet` checks whether the original argument already implements `Iterator`; otherwise it rewrites references with available `iter` or `iter_mut` methods, falling back to `.into_iter()`.

## Dependencies
The module depends on rustc HIR visitors, local resolution, type information, nested body filtering, integer literal checks, parent-expression lookup, trait implementation checks, `has_iter_method`, and `Sugg`.

## Integration points
`loops/mod.rs` imports and reexports these helpers for sibling modules. `explicit_counter_loop` and `manual_memcpy` both use the visitors, while `manual_find`, `manual_flatten`, and `never_loop` use `make_iterator_snippet`.

## Risks
The visitors are intentionally conservative and can miss valid cases involving conditionals, nested loops, nonliteral increments, or post-loop dead code. `make_iterator_snippet` depends on snippet recovery and trait checks to avoid changing iteration semantics.

## Test/build signals
Tests should cover candidate increments, invalidating assignments, mutable borrows, conditionals, continues, declarations without initialization, assignments before loops, post-loop uses, reference iteration snippet generation, and direct iterator arguments.
