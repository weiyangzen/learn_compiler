# Research: sources/rust/src/tools/clippy/clippy_lints/src/semicolon_if_nothing_returned.rs

## Purpose
Implements `SEMICOLON_IF_NOTHING_RETURNED`, suggesting a semicolon after the final expression of a multiline block when that expression returns `()`.

## Important APIs/Data Structures
The pass relies on block tail expressions, typeck result `is_unit`, source snippets, and `from_attr_macro` to exclude attribute macro expansions.

## Control Flow
`check_block` skips expanded blocks, requires a tail expression not from an attribute macro, verifies unit type, checks that the snippet does not already end with `}` or `;`, requires a multiline block, excludes desugared for-loop `DropTemps`, and suggests appending `;`.

## Dependencies
Uses rustc HIR block/expression kinds, type checking, source-map multiline detection, expansion metadata, and Clippy source snippet helpers.

## Integration Points
Late block lint that complements return/semicolon formatting lints. It is pedantic and formatting-oriented.

## Risks
Snippet suffix checks are syntactic and can be affected by macros or unusual formatting. Desugared loops and attr macros need filtering to avoid bad suggestions.

## Test/Build Signals
Tests should cover multiline unit tail calls, non-unit tails, single-line blocks, existing semicolons, macro/attribute macro expansions, for-loop desugaring, and tail blocks ending in braces.
