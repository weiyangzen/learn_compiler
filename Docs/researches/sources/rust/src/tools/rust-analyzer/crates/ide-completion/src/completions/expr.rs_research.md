# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/expr.rs

## Purpose
This module completes expression-position paths, associated items, local names, literals, control-flow keywords, expected-type constructors, functional update defaults, and term-search expressions.

## Important APIs/data structures
- `PathCallback` implements `hir::PathCandidateCallback` for associated item completions.
- `complete_expr_path` is the main expression-path completion entry point.
- `complete_expr` invokes HIR term search for expected-type expression suggestions.
- It uses `PathCompletionCtx`, `PathExprCtx`, `Qualified`, HIR `ScopeDef`, `Complete`, `Name`, and `FxHashSet`.

## Control flow
`complete_expr_path` returns early when a qualifier context is active, then destructures the expression context to decide keyword availability. It handles type-anchor completions, qualified module/type/trait/type-param paths, absolute crate roots, and unqualified expression scope. In unqualified contexts it can add expected ADT literals, qualified enum variants, all applicable names in scope, functional update defaults, expression/control-flow snippets, raw pointer modifiers, `break`/`continue`, and `return` snippets adjusted to block/value and unit/non-unit contexts.

`complete_expr` runs only when term search is enabled, the path is unqualified, and the expected type is meaningful. It calls `hir::term_search` with bounded fuel and renders returned expressions, expanding method targets that have many possible alternatives.

## Dependencies
The module depends heavily on HIR scope/name APIs, associated item iteration, trait exclusion, expected type information, record missing-field analysis, term search, and rendering through `Completions`.

## Integration points
`completions.rs` calls both expression functions for expression path contexts. It also works with `record::add_default_update`, `dot::complete_undotted_self`, snippets, and item-list completions in expression blocks.

## Risks
This is a broad routing module with many context flags; regressions often appear as missing or invalid keyword snippets in edge syntax positions. Associated item filtering differs between expression and type positions for excluded traits. Term search has performance and relevance tradeoffs controlled by config/fuel and expected type quality.

## Test/build signals
No inline tests are in this file, but it is central to expression completion fixtures. Relevant test signals should include qualified paths, associated constants/functions/types, enum variants through aliases/Self, raw pointer modifiers, let/if/else snippets, loop returns, functional update, and term-search output.
