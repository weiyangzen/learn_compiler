# Research: sources/rust-clippy/clippy_lints/src/byte_char_slices.rs

## Purpose

`byte_char_slices.rs` implements `BYTE_CHAR_SLICES`, suggesting byte string literals for arrays or slices of byte character literals.

## Important APIs/Data Structures

The pass is `ByteCharSlice`. Helper `is_byte_char_slices` returns whether the expression had an explicit shared reference and the spans of byte literals. It uses `Sugg::hir_from_snippet` to construct a replacement byte string.

## Control Flow

`check_expr` skips expanded expressions, asks `is_byte_char_slices` to recognize nonempty arrays, optionally behind `&`, and emits a suggestion such as `b"Hello"`. The helper avoids duplicate linting when the parent is already a reference and rejects arrays containing comments, cfg spans, non-byte literals, or mixed syntax contexts. The suggestion dereferences where necessary to preserve array-versus-slice type expectations.

## Dependencies

Dependencies include Clippy diagnostics, source snippet helpers, `Sugg`, parent-expression lookup, comment and cfg span detection, rustc HIR array/address/literal forms, `LitKind::Byte`, and spans.

## Integration Points

This style lint is a late expression pass and depends on adjusted expression type to decide whether an array replacement needs dereferencing.

## Risks

Risks are string escaping and type preservation. The implementation special-cases quote and escaped apostrophe handling and avoids comments/cfg because rewriting could erase user intent or conditional elements.

## Test/Build Signals

Build signals are successful lint pass registration. Tests should cover referenced and unreferenced arrays, quote escaping, apostrophes, comments, cfg attributes, mixed literals, empty arrays, parent references, and array/slice type contexts.
