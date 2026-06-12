# Research: sources/rust-clippy/clippy_lints/src/write/use_debug.rs

## Purpose

`write/use_debug.rs` provides the helper for the `USE_DEBUG` restriction lint. It detects `{:?}` and related debug-format placeholders in collected format arguments.

## Important APIs and Data Structures

- `check()` receives a late context and AST `FormatArgs`.
- It scans `FormatArgsPiece::Placeholder` entries.
- It reports placeholders whose `format_trait` is `FormatTrait::Debug`.

## Control Flow

The helper iterates over the format template and emits a lint at each debug placeholder span when the placeholder has source span information. Parent code suppresses calls to this helper while inside `impl Debug`.

## Dependencies

The helper depends on AST format-args structures, `FormatTrait`, Clippy diagnostic helpers, and the `USE_DEBUG` lint declared in the parent module.

## Integration Points

It is called from `write/mod.rs` after macro and format-args lookup. It shares the parent pass's filtering for macro expansions, tests, and `impl Debug` context.

## Risks

Placeholders without spans are silently ignored. The helper only knows format traits, not whether debug output is user-facing or intentional, so it is intentionally restriction-oriented.

## Test and Build Signals

Tests should cover `{:?}`, `{:#?}`, mixed display/debug placeholders, missing spans if possible, and suppression inside `impl Debug`. Build signals include `FormatTrait::Debug` API stability.
