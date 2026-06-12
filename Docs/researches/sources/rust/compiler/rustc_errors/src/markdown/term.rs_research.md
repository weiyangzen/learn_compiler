# Research: sources/rust/compiler/rustc_errors/src/markdown/term.rs

## Purpose
This file renders normalized markdown AST streams to a terminal byte buffer with ANSI styling, wrapping, indentation, and optional link escape sequences. It is the terminal backend for the lightweight markdown module.

## Important APIs and data structures
`entrypoint` is the crate-private render entry point. `write_stream` and `write_tt` recursively render `MdStream` and `MdTree` values. Thread-local `CURSOR` tracks visible column position and `WIDTH` tracks wrapping width, defaulting to 140. `write_wrapping` writes text with indentation, optional OSC-8 link URLs, and optional `anstyle::Style`.

## Control flow
Rendering walks each token and chooses a style: dimmed code, bold strong text, italic emphasis, strikethrough, cyan styled headings, list prefixes, and horizontal rules. Code blocks can be handed to an external formatter or dimmed directly. Paragraph and line breaks reset the cursor. `write_wrapping` indents at line starts, writes link-prefix escape codes without counting them toward visible width, splits lines at whitespace or `-`/`_` when possible, hard-splits long words at the next whitespace fallback, closes link escapes, and resets style.

## Dependencies
The renderer depends on `anstyle` for terminal styles and the local `MdStream`/`MdTree` AST. It uses standard `Write` and thread-local `Cell` state.

## Integration points
`MdStream::write_anstream_buf` calls this entry point. Tests include this file directly through `#[path = "tests/term.rs"]`, allowing them to adjust the private width thread-local and call private wrapping helpers.

## Risks
`write_wrapping` uses a fixed ten-byte indentation source, so indent values above that bound would slice panic; current list indentation increases by four and is expected to stay small. Width and cursor are thread-local mutable state, so tests and callers must reset or set them carefully. The renderer assumes comments, link definitions, and unresolved reference links have been removed during normalization and marks them unreachable. ANSI escape bytes are intentionally excluded from cursor accounting but still present in buffers.

## Test/build signals
`markdown/tests/term.rs` validates wrapping at width 80, indentation, link escape handling after stripping control bytes, and golden rendering of `input.md` against `output.stdout` with optional blessing. These tests are the main signal for stable terminal formatting.
