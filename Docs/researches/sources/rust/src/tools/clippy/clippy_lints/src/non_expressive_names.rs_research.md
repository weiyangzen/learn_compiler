# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_expressive_names.rs

## Purpose
Implements early lints for unclear binding names: all underscores/digits, too many single-character names, and names that differ by only a small visual edit.

## Important APIs/data structures
`NonExpressiveNames` stores the configured single-character threshold. `SimilarNamesLocalVisitor` tracks existing names and a stack of single-character names by scope. `ExistingName` stores interned symbol, span, length, and similarity exemptions. `SimilarNamesNameVisitor` inspects patterns.

## Control flow
`check_item` and `check_impl_item` run on function bodies outside tests and external macros. `do_check` seeds the visitor with parameters, then walks locals, arms, and blocks. Names are checked after initializer expressions to preserve scope rules. Similarity uses character-level checks, allowed name families, visual similarity pairs, and a one-insertion helper.

## Dependencies
Uses rustc AST visitors, early lint APIs, Clippy config, lint diagnostics, and symbol/span data. It does not require HIR or type checking.

## Integration points
Runs as an `EarlyLintPass`, so it sees syntactic patterns before HIR lowering and intentionally does not recurse into nested item definitions.

## Risks
Name similarity is heuristic and can flag intentional near names or miss semantically confusing names. Scope handling, shorthand struct patterns, or-patterns, tests, and underscore prefixes are special cases.

## Test/build signals
Tests should cover threshold configuration, shadowing, nested scopes, match arms, function parameters, struct shorthand, or-patterns, allowed similar names, uppercase names, tests, and external macro spans.
