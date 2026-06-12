# Research: sources/rust/src/tools/clippy/clippy_lints/src/write/use_debug.rs

## Purpose
This helper implements the `USE_DEBUG` formatting check for use of `{:?}`-style debug formatting.

## Important APIs/Data Structures
- `check` scans a `FormatArgs` template.
- It detects `FormatArgsPiece::Placeholder` with `FormatTrait::Debug` and an available placeholder span.

## Control Flow
For each format template piece, the helper emits `USE_DEBUG` at the placeholder span when the placeholder uses the Debug formatting trait. It does not produce suggestions because replacing debug output requires semantic knowledge.

## Dependencies
It uses Clippy diagnostics, rustc AST format args/pieces/placeholders, `FormatTrait`, and the parent module's `USE_DEBUG` lint constant.

## Integration Points
`write/mod.rs` calls this helper for print/write-family macros unless the traversal is inside an `impl Debug`.

## Risks
The helper only checks collected format args; if collection misses a macro, no lint is emitted. It intentionally does not distinguish user-facing from diagnostic/debug contexts beyond the parent module's `impl Debug` suppression.

## Test/Build Signals
Tests should cover `{:?}`, `{:#?}`, mixed display/debug format strings, and suppression inside `impl Debug`. Build signals include `FormatTrait` enum changes.
