# Research: sources/rust-clippy/clippy_lints/src/matches/single_match.rs

## Purpose
Detects two-arm matches where one arm is nontrivial and the other is empty, suggesting `if let`, or `if let ... else` for related forms. It focuses on readability and avoiding unnecessary match nesting.

## Important APIs/Data Structures
The main entry point is `check`; `report_single_pattern` builds diagnostics. Pattern coverage support uses `PatVisitor`, `PatCtxt`, and `PatState`, including specialized handling for standard enums such as `Option`, `Result`, and `Cow`.

## Control Flow
The check looks for two-arm matches with one empty wildcard-like arm, rejects cases with comments that need preservation, and analyzes whether the nontrivial pattern is suitable. `PatState` tracks whether subpatterns are effectively wildcard coverage to avoid linting cases where future variants could change exhaustiveness expectations. The reporter formats `if let` or equality-check suggestions.

## Dependencies
Uses `clippy_utils` diagnostics, source snippets, pattern helpers, comment checks, and type utilities. Rustc HIR/type APIs provide pattern kinds, ADT variants, and parent statement context.

## Integration Points
Called from `matches/mod.rs` under `SINGLE_MATCH` and `SINGLE_MATCH_ELSE`, depending on arm structure and whether an else branch is present.

## Risks
Pattern exhaustiveness, comments in empty arms, and equality-pattern suggestions are the main risk areas. The code is conservative around or-patterns and complex subpatterns.

## Test/Build Signals
Tests should cover empty block arms with comments, wildcard arms, enum variants, `Option`/`Result`, equality-like matches, nested patterns, or-pattern exclusions, and expression versus statement contexts.
