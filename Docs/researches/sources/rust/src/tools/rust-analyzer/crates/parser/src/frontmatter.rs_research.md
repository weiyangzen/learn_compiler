# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/frontmatter.rs

## Purpose
This file parses optional Rust script shebang and frontmatter blocks copied from Cargo's frontmatter utility. It identifies spans for shebang, opening fence, info string, frontmatter content, closing fence, and remaining Rust content.

## Important APIs and data structures
- `ScriptSource<'s>` stores the raw source and optional span ranges for shebang/frontmatter components plus the content span.
- `ScriptSource::parse(raw) -> Result<ScriptSource, FrontmatterError>` is the main parser.
- Accessors return component strings or spans: `shebang`, `open_span`, `info`, `frontmatter`, `close_span`, `content`, and `content_span`.
- `strip_shebang`, `strip_ws_lines`, and `is_whitespace` provide reusable stripping helpers.
- `FrontmatterError` stores a message, primary span, and visible spans for diagnostics.

## Control flow
Parsing first strips a leading shebang if it is not an inner attribute. It then skips whitespace-only lines, detects an opening fence of at least three `-` characters, parses an optional info suffix, searches for a matching closing fence, validates fewer or extra dashes and unexpected trailing text, sets the Rust content span, and rejects a second frontmatter block later in the file.

## Dependencies
The parser uses `winnow::stream::LocatingSlice` and stream traits for location-aware slicing. It otherwise uses local character classification helpers and standard range types.

## Integration points
`grammar.rs` top-level source parsing expects `SHEBANG` and `FRONTMATTER` tokens before module contents. This file is part of lexer/input preprocessing support that allows script-style Rust files to parse cleanly.

## Risks
Fence matching is strict and span-sensitive; off-by-one errors can misplace diagnostics or Rust content. The shebang logic intentionally treats `#![` as Rust code rather than script shebang, which must stay aligned with lexer behavior. Since this file is copied from Cargo and has dead-code allowances, local divergence should be managed carefully.

## Test/build signals
The inline `frontmatter` grammar test in `grammar.rs` is a visible parser signal. Additional frontmatter-specific tests should cover shebangs, whitespace before fences, shorter/longer closing fences, trailing text, and duplicate frontmatter.
