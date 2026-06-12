# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/typed_hole.rs

## Purpose
This handler reports invalid `_` expressions and suggests concrete replacement terms when the expected type is known.

## Important APIs/data structures
It consumes `hir::TypedHole<'db>`, uses `ClosureStyle`, `FindPathConfig`, `TermSearchConfig`, `TermSearchCtx`, `term_search`, `AssistId`, `GroupLabel`, `Label`, `SourceChange`, `TextEdit`, and `itertools::Itertools::unique`.

## Control flow
`typed_hole` computes the display range, reports a special message for unknown expected types, and otherwise includes the expected type display. `fixes` maps the hole back to the original file, obtains the semantic scope, runs term search with configured fuel and borrow-check options, seeds suggestions with `todo!()`, renders candidate paths/source expressions, deduplicates them, and creates grouped replacement assists.

## Dependencies
The handler depends on semantic scope lookup, term-search infrastructure, path rendering, diagnostics config flags (`term_search_fuel`, `term_search_borrowck`, prelude/absolute/no-std preferences), and nightly status for unstable paths.

## Integration points
It connects type-directed term search to IDE quick fixes. Suggested replacements are standard assists grouped under "Replace `_` with a term".

## Risks
Term search can be expensive or incomplete, so it is bounded by config. Candidate rendering depends on import/path preferences and may produce terms that need additional context. Unknown expected types intentionally skip term suggestions.

## Test/build signals
Tests cover unknown and concrete holes, integer variables, enum variants and const params, local values, struct literals, associated functions, module paths, unsafe/intrinsic contexts, and unordered fix sets.
