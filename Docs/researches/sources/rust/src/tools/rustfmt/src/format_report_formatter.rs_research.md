# Research: sources/rust/src/tools/rustfmt/src/format_report_formatter.rs

## Purpose

This file formats rustfmt warnings and errors from a `FormatReport` into human-readable annotated snippets. It provides a small builder to select colorized or plain output and implements `Display` for rendering the full report.

## Important APIs/Data Structures

- `FormatReportFormatterBuilder<'a>`: holds a borrowed `FormatReport` and an `enable_colors` flag.
- `FormatReportFormatter<'a>`: display wrapper used to render report contents.
- `annotation`: converts a `FormattingError` into an optional `annotate_snippets::Annotation` span.
- `error_kind_to_snippet_annotation_level`: maps rustfmt `ErrorKind` values to `annotate_snippets::Level`.

## Control Flow

Callers construct a builder with `FormatReportFormatterBuilder::new(report)`, optionally call `enable_colors`, then call `build`. The formatter's `Display` implementation borrows the internal error map from the report, chooses a styled or plain `Renderer`, and renders every error grouped by file.

For each error, it derives the title from `ErrorKind`, marks internal errors with id `internal`, attaches a note footer for string/comment unformatted warnings when present, builds a one-line `Snippet` from the stored line buffer, and writes the rendered output. After all diagnostics, it emits a final warning summary when the report is nonempty.

## Dependencies

The file depends on `crate::formatting::FormattingError`, `crate::{ErrorKind, FormatReport}`, `annotate_snippets::{Annotation, Level, Renderer, Snippet}`, and `std::fmt::Display`.

## Integration Points

This formatter is used by rustfmt command-line entrypoints and helper tools such as `git-rustfmt` to print collected formatting warnings. It relies on `FormattingError::format_len`, `is_internal`, and `msg_suffix` from `formatting.rs`, so changes to error range calculation or report internals affect the displayed diagnostics.

## Risks

- `annotation` only emits spans when `format_len` returns a positive length, so diagnostics without a measurable range have no caret annotation.
- `FormattingError::format_len` has `unreachable!()` for unsupported kinds, so adding new `ErrorKind` values to the error map requires updating formatting logic.
- The summary says "previous N errors" using `warning_count`, which may be semantically confusing if warning and error counts differ.
- The formatter borrows report internals via `RefCell`; nested mutable borrows elsewhere would panic at runtime.

## Test/Build Signals

There are no local tests in this file. Coverage comes from any CLI or report tests that snapshot rustfmt diagnostics. Build signals include compatibility with `annotate_snippets` APIs and exhaustive mapping of every `ErrorKind` variant used in formatting reports.
