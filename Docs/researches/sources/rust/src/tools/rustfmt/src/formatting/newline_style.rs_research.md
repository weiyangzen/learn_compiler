# Research: sources/rust/src/tools/rustfmt/src/formatting/newline_style.rs

## Purpose

This file applies rustfmt's configured newline style to formatted output. It supports explicit Unix or Windows line endings, native platform defaults, and auto-detection from the original input text.

## Important APIs/Data Structures

- `apply_newline_style`: public crate-level function that rewrites `formatted_text` in place.
- `EffectiveNewlineStyle`: internal normalized enum with only `Windows` and `Unix`.
- `effective_newline_style`: maps configured `NewlineStyle` and raw input to an effective style.
- `auto_detect_newline_style`: detects CRLF versus LF by inspecting the first line feed in raw input.
- `native_newline_style`: maps the build target to Windows or Unix.
- `convert_to_windows_newlines`: converts LF to CRLF while avoiding duplicating existing CRLF pairs.
- `convert_to_unix_newlines`: replaces CRLF with LF.

## Control Flow

`apply_newline_style` computes an effective style. `Auto` examines the first `\n` in raw input and treats it as Windows if the previous character is `\r`; if no newline exists, it uses the native platform style. The formatted text is then replaced with either the Windows or Unix conversion result.

The Windows converter iterates characters with a peekable iterator, emits `\r\n` for every line feed, suppresses the `\r` in existing CRLF pairs, and preserves standalone carriage returns.

## Dependencies

The file depends on `crate::NewlineStyle` and standard string/iterator behavior. It has no parser or formatter dependencies.

## Integration Points

`formatting.rs` calls `apply_newline_style` after AST formatting and final line checks, just before handing formatted text to the output handler. This makes newline conversion a final output normalization step.

## Risks

- Auto-detection uses only the first line feed, so mixed-newline files follow the first observed style.
- `convert_to_windows_newlines` allocates capacity based on `2 * formatted_text.capacity()`, which may over-allocate for large strings.
- Standalone `\r` characters are intentionally preserved, which is correct for data preservation but can surprise callers expecting full normalization.

## Test/Build Signals

The local test module covers Unix and Windows auto-detection, multibyte characters before CRLF, native fallback with no newlines, explicit Unix and Windows conversion, mixed newline inputs, and preservation of standalone carriage returns.
