# Research: sources/rust-clippy/clippy_lints/src/functions/too_many_lines.rs

## Purpose

`too_many_lines.rs` reports non-closure functions whose body contains more code lines than the configured threshold.

## Important APIs/Data Structures

The public helper is `check_fn`. It uses source-text access through `SpanRangeExt::check_source_text`, tracks block comments manually, and counts lines that contain code after comments and whitespace are ignored.

## Control Flow

`check_fn` skips closures and external macros. It strips enclosing block braces from the body source, trims blank edges, iterates lines, tracks multiline comments, ignores line comments, and increments a code-line count only when non-comment code appears before comment markers. If the threshold is exceeded, it emits at the function def span.

## Dependencies

Dependencies include late lint context, HIR body/expression kinds, source-map text extraction, local def spans, and Clippy diagnostics.

## Integration Points

The module is dispatched by `Functions::check_fn` with the configured `too_many_lines_threshold`.

## Risks

The line counter is source-text based, so unusual strings, raw strings containing comment markers, macro-generated bodies, and formatting edge cases can affect counts. It intentionally avoids closures to prevent duplicate reports with the containing function.

## Test/Build Signals

Tests should cover threshold boundaries, block comments, line comments, blank lines, brace stripping, closures, external macros, raw strings/comment-like text, and custom threshold config.
