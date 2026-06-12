# Research: sources/rust/src/tools/rust-analyzer/xtask/src/publish/notes.rs

## Purpose

Provides the AsciiDoc-to-Markdown converter used before rust-analyzer release notes are sent to GitHub. It supports the subset of AsciiDoc syntax used by rust-analyzer changelog posts.

## Important APIs and Data Structures

The main API is `convert_asciidoc_to_markdown<R: BufRead>`. Internally, `Converter` owns a peekable line iterator and output buffer; `ListNesting` and `ListMarker` track nested list state; `Macro` models inline macros such as `pr`, `commit`, `release`, `kbd`, `image`, and `https`.

## Control Flow

Conversion starts by parsing the document title and skipping AsciiDoc attributes. The main loop dispatches by current line shape: titles, list items, source/listing blocks, titled media blocks, image/video blocks, and paragraphs. Inline macro processing scans character indices, rewrites supported macros, and rejects unknown macro names.

## Dependencies

Depends on `anyhow` for parse failures and the standard `BufRead`/iterator APIs. It is deliberately standalone and does not call an external AsciiDoc processor, so its supported syntax is encoded directly in this file.

## Integration Points

Called by `publish.rs` as the release-note conversion step. Its emitted Markdown is expected to be valid for GitHub release bodies, including fenced code blocks, Markdown images, inline links, keyboard tags, and HTML video tags.

## Risks

Risks are concentrated in the hand-written parser: unsupported AsciiDoc forms fail hard, byte/char position handling can be subtle for non-ASCII text, and macro parsing assumes a simple `name:target[attrs]` shape. Video support accepts only two option forms.

## Test and Build Signals

The file has unit tests for full fixture conversion and inline macro conversion cases. Useful build signals are `cargo test -p xtask publish::notes` or the enclosing xtask test target, plus dry-run publication on real changelog files.
