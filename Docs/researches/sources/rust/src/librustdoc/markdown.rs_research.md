# Research: sources/rust/src/librustdoc/markdown.rs

## Purpose

This file implements standalone markdown-to-HTML rendering for rustdoc. It is used when rustdoc receives a markdown file input rather than Rust source documentation comments.

## Important APIs and Data Structures

- `extract_leading_metadata` separates leading metadata lines that begin with `# ` or `%` from the remaining markdown body.
- `render_and_write(input, options, edition)` writes an HTML file for the markdown input.
- It uses `MarkdownWithToc` or `Markdown` from `crate::html::markdown`, `IdMap`, `ErrorCodes`, `HeadingOffset`, `Escape`, and `RenderOptions`.

## Control Flow

`render_and_write` creates the output directory, derives an `.html` output path from the input filename, builds CSS link tags, sets up playground configuration, opens the output file, extracts metadata, requires a title line, renders markdown with or without a table of contents, and writes a complete HTML document with configured external HTML snippets.

## Dependencies

The module depends on filesystem I/O, `rustc_span::SourceFile`, `Edition`, rustdoc render options, and the shared HTML markdown renderer. It requires session globals because markdown rendering can use compiler-backed symbol interning and doctest-related infrastructure.

## Integration Points

- `lib.rs` dispatches here for non-doctest markdown inputs when HTML non-static files are emitted.
- `RenderOptions` supplies output path, CSS files, external HTML fragments, playground URL, unstable feature mode, and TOC settings.
- `html::markdown` handles actual CommonMark rendering and code block behavior.

## Risks

The metadata requirement is strict: markdown files without an initial `# ` or `%` line fail. Output filename derivation assumes the source file has a usable local path and filename. External HTML snippets are inserted directly, so their validation happens elsewhere.

## Test and Build Signals

Standalone markdown rustdoc tests should cover metadata parsing, TOC/no-TOC behavior, playground links, CSS injection, and generated HTML structure. Filesystem errors are returned as strings and surfaced by the entrypoint.
