# Research: sources/rust/src/tools/clippy/clippy_lints/src/inline_trait_bounds.rs

## Purpose
This file implements `INLINE_TRAIT_BOUNDS`, an early restriction lint that enforces moving inline generic bounds on functions and methods into a `where` clause.

## Important APIs/Data Structures
`InlineTraitBounds` is an `EarlyLintPass`. `lint_fn` finds offending `GenericParam`s with non-empty bounds for lifetime or type params. `build_predicate_text` constructs `T: Bound` text from AST snippets.

## Control Flow
`check_fn` processes free and associated function declarations, skipping foreign functions and external macros. `lint_fn` removes each inline `: bounds` span, builds predicate text, and either appends it to an existing where clause or inserts a new `where` clause before the default return span or after explicit return type. It emits a machine-applicable multipart suggestion.

## Dependencies
The module depends on rustc AST function/generic structures, early lint context, source snippets, and span diagnostics.

## Integration Points
As an early lint, it operates before HIR/type checking and covers syntactic function declarations only, matching the lint's documented limitation.

## Risks
The lint currently excludes structs, enums, and impl blocks. Suggestions are syntax-based and must handle empty/existing where clauses and explicit/default return types correctly.

## Test/Build Signals
Tests should include free functions, associated methods, foreign functions, lifetimes, type params, const params ignored, existing where clauses with and without predicates, explicit return types, default returns, macros, and multiple offenders.
