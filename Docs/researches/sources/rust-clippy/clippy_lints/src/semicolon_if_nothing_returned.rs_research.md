# Research: sources/rust-clippy/clippy_lints/src/semicolon_if_nothing_returned.rs

## Purpose
This file implements `SEMICOLON_IF_NOTHING_RETURNED`, which suggests adding a semicolon to a multiline block whose tail expression has unit type.

## Important APIs/Data Structures
The pass is `SemicolonIfNothingReturned`. `from_attr_macro` identifies attribute macro expansions that should be skipped.

## Control Flow
`check_block` requires a non-expanded block with a tail expression that is not from an attribute macro and whose type is `()`. It obtains a snippet in the block context, rejects snippets ending in `}` or `;`, requires the block to be multiline, and skips desugared `for` loop `DropTemps`. It then suggests appending `;` to the expression snippet.

## Dependencies
It uses typeck results, source snippets with context, source-map multiline checks, HIR block/expression kinds, expansion metadata, and diagnostic suggestions.

## Integration Points
This is a pedantic late block lint. It integrates with rustc type checking to avoid syntactic guesses about unit-returning expressions.

## Risks
The suggestion must not rewrite macro-generated or block-like tail expressions incorrectly. Snippet-ending checks avoid adding semicolons after braces or existing semicolons.

## Test/Build Signals
Tests should cover multiline and single-line blocks, unit-returning calls, non-unit expressions, tail blocks, existing semicolons, attr macros, and for-loop desugaring. Build risks include expansion metadata and expression type APIs.
