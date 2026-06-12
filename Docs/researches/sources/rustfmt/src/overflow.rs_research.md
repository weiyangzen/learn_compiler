# Research: sources/rustfmt/src/overflow.rs

## Purpose
This file formats delimited lists whose items may overflow, such as call arguments, generic arguments, arrays, macro arguments, tuple patterns, and type segments. It centralizes the heuristics for horizontal, vertical, mixed, and special macro layouts.

## Important APIs/Data Structures
`OverflowableItem<'a>` wraps supported AST and rustfmt node types and implements `Rewrite` and `Spanned`. `IntoOverflowableItem` converts source nodes into that enum. Public entry points are `rewrite_with_parens`, `rewrite_with_angle_brackets`, and `rewrite_with_square_brackets`. Internal `Context` stores delimiter strings, item list, shapes, width budgets, and separator overrides.

## Control Flow
The public functions build a `Context`, which itemizes arguments, tries to overflow the last item, chooses a `DefinitiveListTactic`, writes the list, and wraps it with delimiters. Last-item overflow has special cases for closures, control-flow expressions, nested calls, method chains, single-argument calls, and known format-like macros.

## Dependencies
It depends on expression, closure, pattern, type, macro, list-formatting, shape, source-map, and rewrite utilities. It uses config options for style edition, array width, indentation style, trailing commas, and short array thresholds.

## Integration Points
Many formatter modules can delegate delimited list layout here via `IntoOverflowableItem`. `maybe_get_args_offset` is used to apply special layout for `format!`, `assert!`, `write!`, `fail`, and edition-specific macro names.

## Risks
The heuristics are dense and global: changing overflow behavior can affect calls, macros, patterns, arrays, and generics at once. It temporarily mutates `RewriteContext` cells such as `force_one_line_chain` and `use_block`, so early returns or recursion must preserve state. Edition-specific macro behavior can create compatibility regressions.

## Test/Build Signals
No unit tests are embedded. Formatting fixtures should cover long calls, single closure args, nested method calls, macros listed in `SPECIAL_CASE_MACROS`, arrays, generics, tuple patterns, block vs visual indent, and edition 2024 changes.
