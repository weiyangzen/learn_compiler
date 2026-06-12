# Research: sources/rustfmt/src/shape.rs

## Purpose
This file defines rustfmt's indentation and line-width budget model. `Shape` and `Indent` are the core primitives used by rewrite code to decide whether and how text fits.

## Important APIs/Data Structures
`Indent` stores block indentation and alignment. It can be built from a visual width, converted to strings with or without leading newline, and adjusted by block indent/unindent. `Shape` stores available width, indent, and first-line offset, with constructors and transformations for visual indentation, block indentation, width subtraction, offset movement, comments, and infinite width.

## Control Flow
Rewrite code derives new shapes from a parent shape as syntax consumes columns. Fallible methods such as `sub_width`, `offset_left`, `shrink_left`, and `block_left` return `ExceedsMaxWidthError` when budgets cannot fit. Indent string generation uses a static space buffer for common no-tab cases and allocates otherwise.

## Dependencies
It depends on `Config` for max width, tab width, hard tabs, and comment width, plus rustc `Span` for width errors.

## Integration Points
All formatting modules use `Shape` to pass width/indent constraints. `RewriteError` converts `ExceedsMaxWidthError` into user-visible rewrite failures.

## Risks
Incorrect offset or width math cascades across the formatter. Hard-tab handling separates block indent from alignment, so callers must choose `Indent::from_width` or block-only forms correctly. Subtraction implementations can panic if used directly with larger RHS values.

## Test/Build Signals
Embedded tests cover indent addition/subtraction, hard-tab and space string rendering, visual indent, and block indent with/without existing alignment.
