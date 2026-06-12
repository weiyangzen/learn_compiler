# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/single_match.rs

## Purpose
Finds two-arm matches that are better expressed as `if let`, `if let else`, or `if` for booleans, while preserving empty-arm comments and pattern semantics.

## Important APIs/Data Structures
Exports `check`. Internal APIs include `empty_arm_has_comment`, `report_single_pattern`, `PatVisitor`, `PatCtxt`, and `PatState` for pattern rendering and binding analysis.

## Control Flow
The checker identifies a trivial arm and a nontrivial arm, ignores explicit comments in empty arms, distinguishes unit bodies and placeholder patterns, then formats a replacement using source snippets. It analyzes pattern bindings and references to decide whether the suggestion should dereference or use boolean `if` syntax.

## Dependencies
Uses `clippy_utils` diagnostics/source/ty helpers, HIR visitor APIs, rustc type information, arena allocation, and sibling lint constants `MATCH_BOOL`, `SINGLE_MATCH`, and `SINGLE_MATCH_ELSE`.

## Integration Points
Called by `Matches::check_expr` after comments outside arm bodies are extracted. It coordinates with `match_bool`, `match_single_binding`, and `redundant_pattern_match` through dispatcher ordering to avoid duplicate or misleading diagnostics.

## Risks
Suggestions are formatting-heavy and depend on comments, macro spans, pattern ref peeling, and temporary lifetimes. Incorrect binding reconstruction can change borrow semantics or produce uncompilable `if let` code.

## Test/Build Signals
Needs UI coverage for comments, wildcard/empty arms, boolean matches, reference patterns, enum variants, bindings reused in arm bodies, and `SINGLE_MATCH_ELSE` pedantic behavior.
