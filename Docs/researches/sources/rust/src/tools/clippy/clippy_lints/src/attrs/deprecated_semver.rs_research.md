# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/deprecated_semver.rs

## Purpose
This helper validates that `#[deprecated(since = "...")]` values are semver-compliant or approved placeholders.

## Important APIs/Data Structures
`check(cx, span, lit)` inspects a `MetaItemLit`. It accepts `TBD`, rustc's `VERSION_PLACEHOLDER`, and strings parsed by `semver::Version`.

## Control Flow
The function returns early for valid string forms and emits `DEPRECATED_SEMVER` on the provided span otherwise.

## Dependencies
It depends on the parent lint constant, Clippy diagnostics, rustc AST literals, rustc version placeholder, spans, symbols, and the `semver` crate.

## Integration Points
`attrs/mod.rs` calls this when processing `deprecated` attributes and finding a `since` name-value item.

## Risks
Only string literal values are accepted. Semver parser strictness controls behavior, so policy changes require coordinated updates.

## Test/Build Signals
Tests should cover valid semver, `TBD`, `VERSION_PLACEHOLDER`, invalid strings, and non-string literals.
