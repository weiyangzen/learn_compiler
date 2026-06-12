# Research: sources/rust/src/tools/clippy/clippy_lints/src/disallowed_macros.rs

## Purpose
This module implements `DISALLOWED_MACROS`, a configuration-driven style lint that warns when configured macro definitions appear in expansion backtraces, including function-like, derive, and attribute contexts.

## Important APIs/Data Structures
`DisallowedMacros` stores a configured `DefIdMap`, a `seen: FxHashSet<ExpnId>` to avoid duplicate diagnostics, `derive_src` for deriving the correct lint HIR owner, and `early_macro_cache: AttrStorage` for attribute macros found before late linting.

## Control Flow
The private `check` method walks `macro_backtrace(span)`, skips already-seen expansion IDs, and emits when a macro definition is configured as disallowed. Late callbacks invoke `check` for crate-level cached attributes, expressions, statements, types, patterns, items, visibility spans, impl/trait items, foreign items, and paths. Derive macros use `span_lint_hir_and_then` with the tracked ADT owner when possible.

## Dependencies
It depends on Clippy config mapping, macro backtraces, rustc expansion IDs and macro kinds, attribute collection utilities, HIR late lint callbacks, and diagnostics.

## Integration Points
This lint bridges early attribute discovery and late diagnostics. It shares config semantics with other disallowed-path lints and must cooperate with lint levels on derive targets.

## Risks
Macro spans can be repeated across many HIR nodes, so de-duplication by expansion ID is essential but could suppress desired repeated diagnostics. Tracking `derive_src` is subtle because derive expansion spans do not always point to the semantic lint-level owner.

## Test/Build Signals
Tests should cover function-like macros, derives, attribute macros from early cache, repeated macro expansions, binary operator spans created by macros, visibility spans, configured reasons/replacements, and lint allow levels on derive source items.
