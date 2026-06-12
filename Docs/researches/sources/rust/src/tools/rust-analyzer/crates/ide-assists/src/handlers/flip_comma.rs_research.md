# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/flip_comma.rs

## Purpose

This handler implements the `flip_comma` rewrite assist. It swaps the two comma-separated syntax elements adjacent to the comma at the cursor, including special handling for token trees used in attributes.

## Important APIs and Data Structures

- `flip_comma(acc, ctx)` is the assist entry point.
- `non_trivia_sibling` finds previous and next non-whitespace/comment elements around the comma.
- `ast::TokenTree` and `flip_tree` support attribute token-tree contents where an item may be a nested token tree such as `align(2)`.
- `NodeOrToken`, `SyntaxToken`, and `SyntaxKind` are used for token-level slicing and reconstruction.

## Control Flow

The assist finds a comma token at the cursor, locates adjacent non-trivia elements, rejects trailing commas before punctuation, and rejects commas inside macro calls. For normal AST contexts, it swaps the adjacent elements directly with `SyntaxEditor`.

When the comma belongs to a token tree, the handler computes token/tree slices before and after the comma, trims whitespace around the previous and next logical elements, and rebuilds the token tree with those elements swapped while preserving delimiters and surrounding whitespace as much as possible.

## Dependencies

This file depends on syntax-level navigation and `SyntaxFactory` token-tree construction. It intentionally avoids semantic analysis because comma-separated constructs are often purely syntactic.

## Integration Points

The assist is registered as `AssistId::refactor_rewrite("flip_comma")` with the comma as its target. It writes a single-file edit to the current VFS file.

## Risks

Macro calls are excluded because macro input is token syntax with unknown grammar, but attributes still require custom token-tree handling and can be fragile on incomplete input. The normal branch swaps only adjacent non-trivia siblings, which works for many list forms but depends on the parser grouping each list item as a node or token in the expected way. Trailing comma detection uses punctuation on the next sibling and may be conservative.

## Test and Build Signals

Tests cover function parameters, tuple expressions, target range, trailing comma rejection in enum/struct bodies, macro-call rejection, attribute token-tree swaps, and incomplete attribute inapplicability. The test harness uses `check_assist`, `check_assist_not_applicable`, and `check_assist_target`.
