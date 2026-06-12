# Research: sources/rust-clippy/clippy_lints/src/attrs/deprecated_semver.rs

## Purpose
This file validates that deprecation `since` fields use semver-compatible versions or accepted placeholders.

## Important APIs/data structures
The function `check(cx, span, lit)` inspects a `MetaItemLit`. It uses `semver::Version`, `sym::TBD`, and rustc's `VERSION_PLACEHOLDER`.

## Control flow
If the literal is a string and equals `TBD`, equals the rustc placeholder, or parses as semver, the check returns. Otherwise it emits `DEPRECATED_SEMVER` at the provided span.

## Dependencies
It depends on rustc AST literal kinds, parent lint `DEPRECATED_SEMVER`, and the `semver` crate.

## Integration points
Called from the attrs lint pass when inspecting deprecation attributes.

## Risks
Only string literals are accepted; non-string literals fall through to a diagnostic. The accepted placeholder set is hard-coded.

## Test/build signals
UI tests should cover valid semver, placeholders, malformed versions, and non-string literals.
