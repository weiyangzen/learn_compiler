# Research: sources/rustfmt/src/formatting/newline_style.rs

## Purpose

This file applies configured newline policy to formatted output. It supports explicit Unix or Windows newlines, platform-native newlines, and automatic detection from the original input.

## Important APIs and Data Structures

- `apply_newline_style` is the public crate-level entry point used after formatting.
- `EffectiveNewlineStyle` reduces configured style into either `Windows` or `Unix`.
- `effective_newline_style`, `auto_detect_newline_style`, and `native_newline_style` select the target style.
- `convert_to_windows_newlines` and `convert_to_unix_newlines` transform formatted text.

## Control Flow

`apply_newline_style` computes an effective style from `NewlineStyle` and the raw input text. `Auto` scans for the first line feed and treats it as Windows if the preceding character is carriage return; if no newline exists, it falls back to native platform style. The output string is then replaced with either CRLF-converted or LF-converted text.

## Dependencies

The module depends only on `crate::NewlineStyle` and standard string/character operations.

## Integration Points

`formatting.rs` calls `apply_newline_style` at the end of per-file formatting, after line diagnostics and before output handling. It relies on the original snippet to preserve or infer the user's newline convention for `Auto`.

## Risks

Automatic detection only considers the first line feed, so mixed-newline files inherit the first detected style. `convert_to_windows_newlines` preserves standalone carriage returns while normalizing line feeds to CRLF; callers must expect unusual embedded `\r` characters to remain. The Windows conversion reserves capacity based on current capacity rather than length, which is safe but may over-allocate.

## Test and Build Signals

The file has extensive unit tests for Unix, Windows, native fallback, multibyte first lines, mixed newline conversion, and preservation of standalone carriage returns. These tests are the primary behavioral signal for newline handling.
