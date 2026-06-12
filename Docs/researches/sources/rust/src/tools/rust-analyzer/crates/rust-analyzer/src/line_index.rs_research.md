# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/line_index.rs

## Purpose

`line_index.rs` augments `ide::LineIndex` with LSP-specific position encoding and line-ending metadata. It provides the server-side invariant that internal strings use `\n`, while still remembering whether a document originally used CRLF so edits can preserve expected line endings.

## Important APIs and Data Structures

- `PositionEncoding` describes negotiated LSP position encoding: UTF-8 or wide UTF-16/UTF-32 via `WideEncoding`.
- `LineIndex` bundles an `Arc<ide::LineIndex>`, detected `LineEndings`, and `PositionEncoding`.
- `LineEndings` is either `Unix` or `Dos`.
- `LineEndings::normalize` converts `\r\n` to `\n` in place over a byte buffer and reports whether DOS endings were seen.

## Control Flow

`normalize` consumes a `String`, converts it into bytes, and searches for CRLF with `memchr::memmem::Finder`. If no CRLF is found, it reconstructs the original string and returns `Unix`. When CRLF is found, it repeatedly copies non-gap segments down over removed `\r` bytes, tracks the accumulated gap length, truncates the buffer, reconstructs UTF-8 without revalidation, and returns `Dos`.

The function relies on the fact that removing ASCII `\r` bytes from valid UTF-8 at CRLF boundaries preserves valid UTF-8. This line-ending normalization is later paired with `LineIndex` conversions in LSP offset/range handling and formatting output.

## Dependencies

The file depends on `ide::LineIndex`, `ide_db::line_index::WideEncoding`, `triomphe::Arc`, and `memchr` substring search. Tests use only this module.

## Integration Points

`LineIndex` is consumed by `lsp/from_proto.rs` for LSP position-to-offset conversion and by `to_proto` helpers for outbound ranges and edits. `LineEndings::normalize` is used by formatting code in `handlers/request.rs` to compare rustfmt output against the file and decide whether to send a full-file replacement or a diff.

## Risks

The unsafe reconstruction in `normalize` is correct only if the byte surgery never splits or mutates UTF-8 code units beyond removing CR bytes. Mixed line endings report `Dos` if any CRLF appears, which can force whole-file edits after formatting when output line endings differ. Position encoding must match client negotiation; mismatched UTF-8/UTF-16/UTF-32 handling leads to incorrect edits and navigation ranges.

## Test and Build Signals

Local unit tests cover Unix-only, DOS-only, mixed, and no-newline input. Broader signals are correct LSP range conversions for non-ASCII text, formatting preserving or intentionally replacing line endings, and successful semantic-token/completion/edit responses under clients that negotiate UTF-8, UTF-16, or UTF-32 positions.
