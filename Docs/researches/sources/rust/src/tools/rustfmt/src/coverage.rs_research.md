# Research: sources/rust/src/tools/rustfmt/src/coverage.rs

## Purpose

`coverage.rs` transforms snippets that rustfmt did not format when the selected emit mode is coverage reporting.

## Important APIs and Data Structures

- `transform_missing_snippet` is the only public entry point.
- `replace_chars` is the internal helper that masks non-whitespace characters.

## Control Flow

`transform_missing_snippet` checks `config.emit_mode()`. In `EmitMode::Coverage`, it returns an owned string where every non-whitespace character has been replaced with `X` and whitespace is preserved. For all other modes it returns a borrowed copy of the original string through `Cow`.

## Dependencies

The file depends on `Config`, `EmitMode`, and `std::borrow::Cow`.

## Integration Points

Formatting/reporting code can call this when producing output for spans rustfmt could not rewrite. Coverage mode uses the masked output to show shape and coverage without exposing the original unformatted text content.

## Risks

The masking preserves all whitespace exactly, so line/column shape remains visible. Any future coverage semantics that require preserving punctuation classes or Unicode width would need a different transform. Non-coverage modes borrow the input, so callers must not assume ownership.

## Test/Build Signals

There are no local unit tests in this file. Signals are successful builds plus coverage-mode output tests that confirm non-whitespace masking and unchanged behavior for other emit modes.
