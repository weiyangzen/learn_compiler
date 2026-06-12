# Research: sources/rust-clippy/clippy_lints/src/non_expressive_names.rs

## Purpose
Provides early AST lints for unclear local names: only underscores/digits, too many single-character bindings, and confusingly similar bindings in the same scope.

## Important APIs/Data Structures
`NonExpressiveNames` stores the configured single-character threshold. `SimilarNamesLocalVisitor` tracks names and per-scope single-character bindings. `ExistingName` carries interned symbol, span, length, and similarity exemptions.

## Control Flow
The early pass checks function and impl-item bodies outside tests/macros. It seeds the visitor with argument patterns, walks locals, match arms, and blocks with scope save/restore, and evaluates new pattern bindings after initializer expressions. Similarity checks apply exemption lists, visual-similar character pairs, Levenshtein-one insertion logic, and equal-length heuristics.

## Dependencies
Uses rustc AST visitors, early lint context, Clippy config, spans, symbols, and AST pattern/item/function forms.

## Integration Points
Runs before HIR lowering, allowing name/style checks independent of type information.

## Risks
Similarity heuristics can be noisy, so tests and examples must preserve intended exemptions. Shadowing, uppercase names, test functions, and underscore-prefixed bindings are deliberately skipped.

## Test/Build Signals
Tests should cover each lint, nested scopes, match arms, shorthand struct patterns, or-patterns, configured thresholds, exemptions, visually similar characters, tests, and macro expansions.
