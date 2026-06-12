# Research: sources/rust/src/librustdoc/externalfiles.rs

## Purpose
This file loads user-provided external HTML and Markdown fragments for insertion into generated rustdoc pages. It validates file readability and UTF-8, converts Markdown fragments to HTML when needed, and tracks loaded paths for dependency reporting.

## Important APIs/data structures
- `ExternalHtml` stores `in_header`, `before_content`, and `after_content` strings.
- `ExternalHtml::load` loads HTML fragments and Markdown before/after fragments, rendering Markdown into the corresponding HTML sections.
- `LoadStringError` distinguishes read failures from bad UTF-8.
- `load_string` reads one file, records it in `loaded_paths`, emits diagnostics, and returns UTF-8 text.
- `load_external_files` concatenates multiple files with trailing newlines.

## Control flow
`ExternalHtml::load` builds error-code support from nightly status, loads raw header/before/after HTML files, loads Markdown-specific before/after files, renders those Markdown strings into the before/after HTML buffers with `HeadingOffset::H2`, and returns the composed `ExternalHtml`. Any failed load aborts by returning `None`.

## Dependencies
The file depends on `std::fs`, UTF-8 conversion, rustc diagnostics and editions, `serde::Serialize`, and rustdoc markdown rendering types (`Markdown`, `IdMap`, `ErrorCodes`, `Playground`, `HeadingOffset`).

## Integration points
`config.rs` calls `ExternalHtml::load` while parsing CLI options and passes the result into `RenderOptions`. HTML and standalone Markdown renderers consume the stored fragments. `loaded_paths` is shared with dependency tracking so external assets can affect rebuilds.

## Risks
All external fragments must be UTF-8; binary or incorrectly encoded files produce diagnostics and abort loading. Markdown rendering is unwrapped after writing into strings, relying on string writes being infallible. Fragment order and inserted newlines affect final HTML output.

## Test/build signals
No local tests are present. Signals come from CLI/render tests using `--html-in-header`, `--html-before-content`, `--html-after-content`, `--markdown-before-content`, and `--markdown-after-content`, plus dependency-info tests that inspect loaded paths.
