# Research: sources/rust-clippy/clippy_lints/src/semicolon_block.rs

## Purpose
This file implements `SEMICOLON_INSIDE_BLOCK` and `SEMICOLON_OUTSIDE_BLOCK`, restriction lints that enforce a consistent placement of semicolons around block expressions.

## Important APIs/Data Structures
`SemicolonBlock` stores two config flags: `semicolon_inside_block_ignore_singleline` and `semicolon_outside_block_ignore_multiline`. Helpers `semicolon_inside_block`, `semicolon_outside_block`, and `get_line` build multipart move suggestions.

## Control Flow
`check_stmt` handles two statement shapes. For expression statements containing a block whose last statement has an internal semicolon, it may suggest moving that semicolon outside. For semicolon statements containing a block with a tail expression, it may suggest moving the outer semicolon inside. Config flags suppress single-line or multiline cases, and attributes/targeted break blocks are filtered.

## Dependencies
The lint uses Clippy config, source-map semicolon discovery for macro-call statements, span source text, line lookup, HIR block/statement structures, lint context feature checks, and multipart suggestions.

## Integration Points
It is a late statement lint and reads Clippy formatting policy configuration. It must cooperate with statement expression attributes and macro-call semicolon spans.

## Risks
Moving semicolons can accidentally change parsing around parenthesized block expressions or blocks targeted by `break`; those cases are filtered. Macro-call semicolon spans require source-map support.

## Test/Build Signals
Tests should cover inside/outside movement, single-line and multiline config, unsafe blocks, macro calls, parenthesized blocks, statement attributes, targeted break blocks, and expansion spans. Build risks include source-map semicolon APIs and HIR statement forms.
