# Research: sources/rust/compiler/rustc_parse/src/parser/tokenstream/tests.rs

## Purpose
This file contains unit tests for `rustc_ast::tokenstream::TokenStream` behavior as used by the parser. The tests validate stream construction from source strings, concatenation, equality, emptiness, and joint-token collapsing for the `...` token.

## Important APIs/Data Structures
- `TokenStream` is the central stream container under test, including `default`, `push_stream`, `push_tree`, `iter`, `is_empty`, and `token_alone`.
- `TokenTree` is used directly in `test_dotdotdot` to construct joint and alone dot tokens.
- `token::Ident`, `token::Dot`, `token::DotDotDot`, and `IdentIsRaw` provide token kinds used by the tested streams.
- `Span::with_root_ctxt` and `BytePos` create deterministic spans for manually constructed tokens.
- `create_default_session_globals_then` wraps each test so symbol interning and session globals are available.
- `string_to_stream` from `crate::parser::tests` converts source snippets into parser token streams for comparison.

## Control Flow
Each test creates one or more token streams inside `create_default_session_globals_then`. Most tests use `string_to_ts` to parse a small source string into a `TokenStream`, then compare it with another parsed or manually assembled stream. `cmp_token_stream` compares streams with `eq_unspanned`, so tests can focus on token identity independent of span differences. `test_dotdotdot` manually pushes two joint dot tokens and one alone dot token, then confirms iteration treats the sequence as one `...` token.

## Dependencies
The file depends on `rustc_ast::token`, `rustc_ast::tokenstream`, and `rustc_span` for token and span construction. It also depends on the parser test helper `string_to_stream` to produce realistic token streams from strings.

## Integration Points
These tests exercise invariants expected by parser tokenstream consumers: concatenating streams should preserve token order, collecting an iterator back into a stream should be bijective, equality should distinguish grouped tokens from flat token sequences, and joint punctuation should combine into compound tokens during iteration.

## Risks
The tests intentionally ignore spans in some comparisons, so they do not protect span-preservation behavior. The cases are small and mostly path or delimiter examples; regressions involving nested groups, comments, doc comments, or edition-sensitive tokenization would need other coverage. `test_dotdotdot` is sensitive to token spacing semantics because the expected count relies on joint-token fusion.

## Test/Build Signals
The file is itself a Rust unit test module. Useful signals are successful execution of the listed `#[test]` functions and continued compilation against `TokenStream`, `TokenTree`, span, token, and parser test helper APIs.
