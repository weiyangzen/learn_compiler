# Research: sources/rustfmt/src/format_report_formatter.rs

## Purpose

This file formats rustfmt warnings and errors in a human-readable annotated snippet style. It turns a `FormatReport`'s internal per-file `FormattingError` map into plain or colored output suitable for CLI display.

## Important APIs and Data Structures

- `FormatReportFormatterBuilder<'a>` owns display options for a borrowed `FormatReport`.
- `FormatReportFormatter<'a>` implements `Display`.
- `annotation` converts `FormattingError::format_len` into an `annotate_snippets::Annotation`.
- `error_kind_to_snippet_annotation_level` maps rustfmt `ErrorKind` variants to error or warning severity.

## Control Flow

Clients construct a builder with `new`, optionally call `enable_colors`, and then call `build`. The `Display` implementation borrows the report internals, chooses a styled or plain `Renderer`, and iterates over each file and formatting error. For each error it builds a severity title, marks internal errors with an `internal` id, attaches any warning suffix note, creates a snippet from the saved line buffer and line number, renders the message, and writes a trailing summary warning if any errors were printed.

## Dependencies

The module depends on `crate::formatting::FormattingError`, `crate::{ErrorKind, FormatReport}`, `annotate_snippets`, and `std::fmt`.

## Integration Points

This formatter is used by CLI-facing code such as `git-rustfmt` and likely the main rustfmt executable to show collected `FormatReport` warnings. It relies on `FormattingError` preserving line text and span-like ranges and on `FormatReport` exposing warning counts and internal storage.

## Risks

The output depends on `FormattingError::format_len`; if an `ErrorKind` reaches `annotation` without a supported range calculation, `format_len` can panic. Origin strings use `file:line`, so unusual `FileName` display forms affect diagnostics. The report internals are borrowed directly, so changes to `FormatReport` storage shape require coordinated updates.

## Test and Build Signals

There are no local tests in this file. Build coverage verifies the `ErrorKind` match is exhaustive for the current enum. Behavioral coverage likely comes from CLI snapshot or integration tests that compare rustfmt warning output.
