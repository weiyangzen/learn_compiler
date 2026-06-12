# Research: sources/rust-clippy/clippy_lints/src/types/option_option.rs

## Purpose
Implements `OPTION_OPTION`, warning on `Option<Option<T>>` in signatures and type definitions.

## Important APIs/Data Structures
`check` receives the current HIR type, its `QPath`, and resolved `DefId`.

## Control Flow
The function verifies the outer type is `Option`, extracts the first generic type, confirms that it also resolves to the same `Option` definition, and emits a diagnostic with a help message using the inner option snippet.

## Dependencies
Uses diagnostic item lookup for `Option`, `qpath_generic_tys`, path resolution helpers, snippets, and `span_lint_and_then`.

## Integration Points
Called from `types/mod.rs` while checking path types outside bodies and under API-change gating.

## Risks
Three-state APIs may intentionally use nested options, so the lint recommends a custom enum but cannot prove intent.

## Test/Build Signals
UI tests should cover nested options, type aliases/generic paths, non-option nested types, exported API suppression, and snippet quality.
