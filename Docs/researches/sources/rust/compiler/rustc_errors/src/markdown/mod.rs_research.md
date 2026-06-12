# Research: sources/rust/compiler/rustc_errors/src/markdown/mod.rs

## Purpose
This file defines the public surface for a lightweight markdown parser and terminal renderer used by `rustc_errors`. It exposes an AST-like token stream and simple parse/write entry points.

## Important APIs and data structures
`MdStream<'a>` wraps `Vec<MdTree<'a>>` and provides `parse_str` plus `write_anstream_buf`. `MdTree<'a>` represents comments, code blocks, inline code, strong/emphasis/strikethrough text, plain text, links, reference links, link definitions, paragraph and line breaks, horizontal rules, headings, and ordered/unordered list items. `create_stdout_bufwtr` creates an `anstream::Stdout` configured for always-on color.

## Control flow
`MdStream::parse_str` delegates to `parse::entrypoint`. `write_anstream_buf` delegates to `term::entrypoint`, passing an optional code-block formatter. The actual parser and renderer are private modules re-exported only through these methods and the shared AST types.

## Dependencies
The file depends on standard I/O and `anstream` for stdout buffering. It owns the module boundary for `markdown::parse` and `markdown::term`.

## Integration points
Consumers can parse markdown diagnostic or explanation content and render it to terminal buffers without pulling in a full markdown engine. The AST type is shared with parser and renderer tests under `markdown/tests`.

## Risks
The markdown language is intentionally limited and not CommonMark-complete. Because `MdTree` borrows source text, consumers must respect input lifetimes. Render behavior depends on private parser normalization and terminal width state in `term.rs`.

## Test/build signals
Parser tests in `markdown/tests/parse.rs` validate AST construction and normalization. Renderer tests in `markdown/tests/term.rs` validate wrapping and golden terminal output. Build signal catches enum exhaustiveness between parser and renderer.
