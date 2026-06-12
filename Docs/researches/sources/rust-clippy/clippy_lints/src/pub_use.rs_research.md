# Research: sources/rust-clippy/clippy_lints/src/pub_use.rs

## Purpose
Restricts `pub use` re-exports.

## Important APIs/Data Structures
Defines `PUB_USE` and the early lint pass `PubUse`.

## Control Flow
`check_item` matches AST use items and reports when visibility is exactly public.

## Dependencies
Uses rustc AST `ItemKind::Use`, `VisibilityKind::Public`, `EarlyContext`, and `span_lint_and_then`.

## Integration Points
Runs as an early lint pass before HIR and type checking.

## Risks
Only exactly public visibility is matched; restricted visibility forms are not reported by this implementation.

## Test/Build Signals
Tests should include `pub use`, private `use`, restricted visibility `pub(crate) use`, nested modules, glob imports, and diagnostic help text.
