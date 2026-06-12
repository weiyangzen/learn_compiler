# Research: sources/rust/src/tools/clippy/clippy_lints/src/semicolon_block.rs

## Purpose
Implements `SEMICOLON_INSIDE_BLOCK` and `SEMICOLON_OUTSIDE_BLOCK`, restriction lints enforcing consistent placement of semicolons around block expressions.

## Important APIs/Data Structures
`SemicolonBlock` stores config flags for ignoring single-line inside-block suggestions and multiline outside-block suggestions. Methods `semicolon_inside_block` and `semicolon_outside_block` build multipart span edits. `get_line` supports line-based config checks.

## Control Flow
`check_stmt` handles expression statements that are blocks with a final semicolon statement, suggesting moving that semicolon outside, and semicolon statements whose expression is a block with a tail expression, suggesting moving the semicolon inside.

## Dependencies
Uses `clippy_config`, rustc HIR statements/blocks, source-map semicolon detection for macro-call statements, span source text checks, and multipart diagnostics.

## Integration Points
Registered as one pass for two opposite restriction lints. Config determines whether some single-line or multiline forms are ignored.

## Risks
Removing outside semicolons near parenthesized blocks can change parsing into function calls, so those cases are skipped. Macro call semicolon spans require source-map-specific handling.

## Test/Build Signals
Tests should cover unsafe/block expressions, single-line and multiline config behavior, macro call statements, parenthesized blocks, targeted-by-break blocks, statement attributes, and generated spans.
