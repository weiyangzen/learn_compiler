# Research: sources/rust/compiler/rustc_parse/src/lexer/unescape_error_reporting.rs

## Purpose

This file converts literal unescape failures from `rustc_literal_escaper` into user-facing compiler diagnostics. It centralizes escape-sequence error reporting for char, byte, string, raw string, byte string, and C string contexts, including suggestions for common mistakes.

## Important APIs and Data Structures

- `emit_unescape_error(...) -> Option<ErrorGuaranteed>` is the main API. It receives the literal text, full literal span, precise error span, literal `Mode`, byte range inside the literal body, and `EscapeError`.
- `foreign_escape_suggestion(diag, (escaped_char, escape_span), err_span)` adds C-style escape guidance for escapes that Rust does not support directly.
- `escaped_char(c)` formats a character for diagnostics, leaving printable ASCII unescaped and using `escape_default` for other characters.
- Diagnostic payload types from `crate::errors` include `UnescapeError`, `MoreThanOneCharNote`, `MoreThanOneCharSugg`, and `NoBraceUnicodeSub`.

## Control Flow

`emit_unescape_error` logs input details, defines a local `last_char` helper to identify the final character and span in the offending range, and matches on `EscapeError`. Most variants immediately call `dcx.emit_err` with a structured `UnescapeError`. Some variants manually build a `Diag` to attach labels, help text, or multipart suggestions before emitting.

The `MoreThanOneChar` branch performs extra analysis. It checks whether a char literal is a base character plus combining marks, tries NFC normalization, and may suggest a normalized single character. If there is exactly one printable non-whitespace character surrounded by invisible characters, it suggests removing non-printing content. Otherwise it suggests converting the char literal into a string or byte string, carefully escaping embedded quotes.

Invalid escapes are split by mode. Byte and byte-string literals report unknown byte escapes, while character and string modes report unknown character escapes. The branch adds raw-string suggestions for ordinary string/char literals, formatting-brace help for escaped braces, carriage-return help for isolated `\r`, and foreign escape suggestions where applicable.

Warnings are special: `UnskippedWhitespaceWarning` and `MultipleSkippedLinesWarning` emit warnings and return `None`; all error cases return `Some(ErrorGuaranteed)`.

## Dependencies

- `rustc_literal_escaper::{EscapeError, Mode}` supplies the lower-level escape parser result and literal context.
- `rustc_errors::{Applicability, Diag, DiagCtxtHandle, ErrorGuaranteed}` provides diagnostic construction and emission.
- `rustc_span::{BytePos, Span}` drives precise span slicing for literal interiors.
- `unicode_normalization` and `unicode_width` are used for multi-character char literal recovery and invisible-character handling.
- `crate::errors` defines structured diagnostic variants consumed by `dcx.emit_err`.

## Integration Points

The lexer calls this module after literal unescaping fails. Its return value tells callers whether a hard error was emitted or only a warning occurred. The emitted suggestions directly affect rustc UI output for invalid literal escapes and are coupled to `Mode` semantics such as byte-only ASCII restrictions, raw-byte-string limitations, and double-quoted literal behavior.

## Risks

- Span arithmetic relies on `range` indexing and UTF-8 byte lengths. Bad ranges or mismatched spans would produce incorrect labels.
- Suggestion applicability varies by branch; overly confident applicability could enable incorrect machine fixes.
- The `MoreThanOneChar` branch performs Unicode normalization and width checks, so Unicode version consistency matters.
- Raw byte strings intentionally avoid escape suggestions because escapes are not active there; changing that would produce invalid fixes.
- The invalid escape branch has a precedence-sensitive condition for brace help, so edits should preserve intended matching for `{` and `}` in string modes.

## Test and Build Signals

This file has no inline tests. Build signals include successful compilation against `rustc_literal_escaper::EscapeError` variants and `crate::errors` diagnostic structs. UI tests should cover invalid Unicode escapes, overlong escapes, missing braces, non-ASCII byte literals, multi-character char literals with combining marks, raw-string carriage returns, C-style foreign escapes, warning-only skipped whitespace, and precise suggestions for quote conversion.
