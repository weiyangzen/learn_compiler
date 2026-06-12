# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_iter_for_each_to_for.rs

## Purpose
This file implements bidirectional loop assists: converting `Iterator::for_each` calls into `for` loops, and converting `for` loops into `.for_each(...)` calls.

## Important APIs/Data Structures
- `convert_iter_for_each_to_for(acc, ctx)` validates a `.for_each` method call with a closure and builds an `ast::ForExpr`.
- `convert_for_loop_with_for_each(acc, ctx)` converts a `ForExpr` into a method-call statement.
- `validate_method_call_expr` checks cursor placement, method name, and that the receiver implements `core::iter::Iterator`.
- `is_ref_and_impls_iter_method` chooses `iter` or `iter_mut` for reference iterables when those methods return iterators.
- `impls_core_iter` detects existing iterators, and `wrap_paren` protects receiver precedence.

## Control Flow
For `.for_each` to `for`, the handler requires a method call at the cursor, a closure first argument, a single closure pattern parameter, and an iterator receiver. It replaces either the whole expression statement or just the method call with `for pat in receiver { body }`, preserving indentation and converting non-block closure bodies into blocks.

For `for` to `.for_each`, the handler extracts iterable, pattern, and body, rejects cursors inside the body, determines whether the iterable already implements `Iterator` or should call `iter`/`iter_mut`/`into_iter`, wraps the receiver for postfix syntax, creates a closure argument from the loop pattern and body, and replaces the loop with an expression statement calling `.for_each`.

## Dependencies
The file depends on HIR semantic type checks and method candidate iteration, `FamousDefs` for `core::iter::Iterator`, AST factories/edit helpers, and local parenthesizing utilities.

## Integration Points
Both assists register `refactor_rewrite` edits. They integrate with semantic analysis to avoid offering `.for_each` conversion for arbitrary methods and to preserve borrowing/ownership behavior for reference loops.

## Risks
The main risk is preserving iterator and borrow semantics when choosing direct receiver, `iter`, `iter_mut`, or `into_iter`. The `.for_each` to `for` path assumes the closure's first parameter represents the loop pattern and does not handle all closure parameter edge cases. Formatting and semicolon preservation differ depending on whether the method call is inside an expression statement.

## Test/Build Signals
Tests cover both directions, block and expression closure bodies, tuple patterns, invalid cursor positions, non-iterator receivers, reference iterables with `iter`/`iter_mut`, already-iterator cases, and non-applicability inside loop bodies. Coverage markers track invalid cursor position, body-position rejection, and already-iterator detection.
