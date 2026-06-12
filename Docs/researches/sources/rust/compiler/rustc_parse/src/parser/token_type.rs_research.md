# Research: sources/rust/compiler/rustc_parse/src/parser/token_type.rs

## Purpose

`token_type.rs` defines the compact token-category layer used by the parser's expected-token diagnostics. It maps concrete tokens and keyword-like symbols to a small C-style `TokenType` enum, provides the `exp!` macro used throughout parser `check`/`eat`/`expect` calls, and implements a `u128` bitset for the hot `Parser::expected_token_types` path.

## Important APIs and Data Structures

- `TokenType` enumerates expression operators, binary operators, structural punctuation, generic categories such as `Operator`, `Ident`, `Lifetime`, `Path`, `Type`, and `Const`, Rust keywords, and keyword-like symbols used in parser diagnostics.
- `from_u32_match!` and `TokenType::from_u32` convert bit positions back to enum variants for iteration.
- `TokenType::is_keyword` maps keyword and keyword-like token types to `Symbol` values from `kw` or `sym`.
- `TokenType::to_string` formats expected-token display text consistently with parser diagnostics.
- `ExpTokenPair` and `ExpKeywordPair` pair concrete token/keyword values with their diagnostic `TokenType`.
- The exported `exp!` macro constructs these pairs and is the common call-site shorthand in parser code.
- `TokenTypeSet` and `TokenTypeSetIter` implement the compact expected-token set.

## Control Flow

Parser call sites invoke `exp!(...)` when checking, eating, or expecting tokens. The macro expands to either an `ExpTokenPair` for punctuation/operators/delimiters or an `ExpKeywordPair` for keywords and keyword-like symbols. Parser methods use the concrete token for matching and insert the paired `TokenType` into `expected_token_types` when the token is not present.

When diagnostics need to report expected tokens, `TokenTypeSet::iter` walks the `u128` bitset by repeatedly finding the trailing set bit, clearing it, and converting the bit index through `TokenType::from_u32`. Each returned token type is then rendered by `to_string`, which either returns punctuation/category wording or formats the mapped keyword symbol.

## Dependencies

This file depends only on `rustc_ast::token::TokenKind` for concrete token kinds and `rustc_span::symbol::{kw, sym, Symbol}` for keywords and keyword-like symbols. It is consumed by parser core methods and imported by parser submodules such as `path.rs` when they add expected token hints manually.

## Integration Points

`exp!` is used throughout the parser modules, including pattern, path, statement, expression, type, item, and attribute parsing. `TokenTypeSet` backs `Parser::expected_token_types`, so this file directly shapes "expected ..." and "expected one of ..." diagnostics. `path.rs` manually inserts `TokenType::Lt` and `TokenType::OpenParen` when generic or parenthesized path arguments may start. Keyword additions in lexer/symbol tables need matching `TokenType`, `from_u32`, `is_keyword`, `to_string`, and `exp!` entries if parser diagnostics should mention them.

## Risks

The enum is intentionally constrained to 128 variants so `TokenTypeSet` fits in a `u128`; adding variants beyond that silently breaks the design unless the bitset changes. `from_u32` must stay synchronized with every enum variant that can be inserted, or iteration can panic on valid bits. `is_keyword`, `to_string`, and `exp!` must also stay synchronized with keyword variants; omissions can produce panics or incorrect diagnostic text. Variant ordering is used as bit positions, so reordering is observable for diagnostic ordering.

## Test and Build Signals

Build signals include successful compilation of all parser modules using `exp!` and no panic paths from `TokenTypeSetIter`. Diagnostic tests and UI parser tests are the primary behavioral signals: expected-token lists should remain stable and include newly added tokens where parser call sites request them. The hard `assert_eq!(num_bits, 128)` in iteration confirms the bitset width assumption at runtime during tests.
