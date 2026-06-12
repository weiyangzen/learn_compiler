# Research: sources/rust/src/tools/rustfmt/src/overflow.rs

## Purpose
This file formats delimited lists whose last item may overflow to multiple lines, such as function calls, tuple patterns, generic arguments, arrays, macro arguments, attributes, and types.

## Important APIs/data structures
`OverflowableItem` is a tagged wrapper over AST nodes and rustfmt helper types. `IntoOverflowableItem` converts supported values into that wrapper. `rewrite_with_parens`, `rewrite_with_angle_brackets`, and `rewrite_with_square_brackets` are the entry points. Internal `Context` stores list items, delimiters, shapes, max widths, and separator policy.

## Control flow
The entry points build a `Context`, convert items into `OverflowableItem`s, compute one-line and nested shapes, itemize the list, and choose a tactic. `try_overflow_last_item` tests whether the last item can be rewritten with its first line on the call line and full body below. `wrap_items` then places delimiters either inline or around a nested block.

## Dependencies
The file depends heavily on `lists`, `Shape`, `Rewrite`, expression and type overflow predicates, macro arguments, tuple pattern fields, list tactics, and style edition configuration.

## Integration points
Expression, pattern, type, macro, and item formatting call these helpers for common list layout. `maybe_get_args_offset` special-cases formatting-like macros and attributes for mixed horizontal/vertical layouts.

## Risks
Layout decisions depend on accurate width accounting and on reusing rewritten placeholder text for the last item. Method chains, closures, special macros, block-vs-visual indentation, and edition-specific behavior can regress subtly.

## Test/build signals
Useful tests include long calls with closures, nested method calls, format-like macros, arrays, tuple patterns, generics, visual indent fallback to block indent, and Edition 2024 style changes.
