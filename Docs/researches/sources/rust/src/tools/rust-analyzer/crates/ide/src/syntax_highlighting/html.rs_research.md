# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/html.rs

## Purpose

This file renders highlighted Rust source as standalone HTML, primarily for debugging and test visualization.

## Important APIs/data structures

- `highlight_as_html_with_config(db, config, file_id, rainbow)` renders with a caller-supplied `HighlightConfig`.
- `highlight_as_html(db, file_id, rainbow)` provides the default full-feature config.
- `STYLE` contains built-in CSS classes matching highlight tag/modifier display strings.
- `html_escape` escapes angle brackets in source chunks.

## Control flow

The renderer attaches the file edition, parses the source, computes highlight ranges with the shared `highlight` function, and slices the source text by each range. Empty highlights are written as plain escaped text. Non-empty highlights are wrapped in `span` elements whose classes are derived from `Highlight::to_string()` with dot separators replaced by spaces. When rainbow mode is enabled and a range has a binding hash, a deterministic HSL color is generated with `oorandom`.

## Dependencies

The file depends on HIR `Semantics`, fixture configuration for the default highlighter config, `oorandom` for rainbow colors, `stdx::format_to`, syntax parsing, and local `HighlightConfig`/`highlight` APIs.

## Integration points

This is exported by the parent `syntax_highlighting` module. It uses the same highlight pipeline as semantic-token output, so HTML output is a direct visualization of IDE classifications.

## Risks

`html_escape` only replaces `<` and `>`, with a FIXME noting it is not complete HTML escaping. CSS class names are coupled to `tags.rs` display output. Source slicing assumes flattened highlight ranges cover the relevant text in order.

## Test/build signals

There are no in-file tests. The function compiles against the parent highlight API and default config fields; visual correctness is generally checked through syntax-highlighting HTML test data referenced by the parent test module.
