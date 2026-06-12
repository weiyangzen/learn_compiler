# Research: sources/rust/src/tools/rustfmt/src/shape.rs

## Purpose
This file models indentation and remaining width budgets for formatting decisions.

## Important APIs/data structures
`Indent` stores block indentation and visual alignment. `Shape` stores available width, indent, and current line offset. `INFINITE_SHAPE_WIDTH` provides a large practical unlimited width.

## Control flow
Formatting code constructs shapes through `legacy` or `indented`, then transforms them with visual/block indentation, width subtraction, offset movement, max-width recomputation, and comment-specific constraints. Width underflow can return `ExceedsMaxWidthError`.

## Dependencies
It depends on `Config` for `tab_spaces`, `hard_tabs`, `max_width`, and `comment_width`, and on `Span` for error reporting.

## Integration points
Every `Rewrite` implementation receives a `Shape`. List, pair, string, comment, expression, pattern, and item formatting all rely on shape transformations for layout decisions.

## Risks
Width and offset semantics are nontrivial. Incorrect transformations can either overrun max width or force unnecessary multiline formatting. Hard-tab handling and reusable indentation string slices require careful bounds.

## Test/build signals
Embedded tests cover indent arithmetic and string generation. Broader signals are max-width-sensitive rustfmt tests, hard-tab configurations, comment wrapping, and visual versus block indent outputs.
