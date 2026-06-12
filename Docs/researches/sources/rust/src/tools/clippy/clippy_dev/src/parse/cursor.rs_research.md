# Research: sources/rust/src/tools/clippy/clippy_dev/src/parse/cursor.rs

## Purpose
This file provides a lightweight token cursor used by `clippy_dev` parsing code. It lexes Rust source on demand and exposes pattern matching helpers tailored to Clippy macro declarations.

## Important APIs/Data Structures
`Pat<'a>` defines matchable token patterns, including exact identifiers, punctuation, string literals, optional lifetime arguments, comments, and capture forms. `Capture` stores byte offsets and lengths into the original source text. `Cursor<'txt>` wraps `rustc_lexer::Cursor`, tracks the current token and byte position, and exposes `peek`, `peek_text`, `step`, `find_ident`, `find_any_ident`, `match_ident`, `capture_ident`, `find_pat`, `match_all`, and `match_pat`.

## Control Flow
`Cursor::new` primes the first token. `match_impl` skips whitespace, optionally consumes comments, handles compound tokens such as `::` and `=>`, writes captures into caller-provided slots, and returns success or failure. Higher-level methods either scan forward until a target token appears or attempt sequential pattern matching at the current position.

## Dependencies
The implementation depends directly on `rustc_lexer::{Cursor, TokenKind, LiteralKind}` and standard slice iteration for capture assignment.

## Integration Points
`parse.rs` uses this cursor to recognize lint declaration macros and pass macros without invoking the full Rust parser. Captures are interpreted by the parse context against the original source string.

## Risks
Multi-token patterns may consume partial input on failure, which callers must account for. The byte-range model assumes captures always originate from the same source text. Pattern support is intentionally narrow, so new macro syntaxes may require adding `Pat` variants or changing `match_impl`.

## Test/Build Signals
Compiling `clippy_dev` validates token-kind usage. Behavioral tests should cover whitespace/comment skipping, raw and normal string literals, optional lifetime captures, failed compound-token matches, and declaration snippets consumed by `parse.rs`.
