# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/token_ext.rs

## Purpose
This file provides handwritten semantic helpers for the generated token wrappers. It classifies comments and whitespace, computes string quote/content ranges, unescapes string-like literals, parses numeric literal parts and suffixes, and provides value extraction for char, byte, and string tokens.

## Important APIs/Data Structures
- Comment helpers on `ast::Comment`: `kind`, `is_doc`, `is_inner`, `is_outer`, `prefix`, and `doc_comment`.
- `CommentKind`, `CommentShape`, and `CommentPlacement`.
- `ast::Whitespace::spans_multiple_lines`.
- `QuoteOffsets` for opening quote, closing quote, and content ranges.
- `IsString` trait for string-like tokens, including raw-prefix handling, quote ranges, escape-range iteration, and range/offset mapping.
- `IsString` implementations for `ast::String`, `ast::ByteString`, `ast::CString`, and `AnyString`.
- Literal value helpers for `ast::String`, `ast::ByteString`, `ast::CString`, `ast::Char`, and `ast::Byte`.
- Numeric helpers for `ast::IntNumber`, `ast::FloatNumber`, and `Radix`.
- `AnyString`: union wrapper over string, byte string, and C string tokens.

## Control Flow
Comment classification scans a prefix table in order, with special cases to avoid treating `/**/`, `/***`, and `////` as doc comments. Doc-comment extraction strips the prefix and, for block comments, an optional closing `*/`.

String handling locates quotes, maps token-relative ranges to file ranges, then delegates unescaping to `rustc_literal_escaper`. Value extraction optimizes for borrowed output: it only allocates when an escape changes the content or byte representation.

Integer parsing determines radix from prefixes, splits suffixes by alphabetic start rules, removes underscores, and parses as `u128`. Float parsing separates the numeric portion from suffixes while preserving exponent notation.

## Dependencies
- Uses `rustc_literal_escaper` for Rust literal unescaping.
- Uses `std::borrow::Cow`, `std::ops::Range`, and `std::num::ParseIntError`.
- Depends on crate `TextRange`, `TextSize`, generated AST tokens, `AstToken`, and `stdx::always`.
- Tests use `rustc_apfloat` and `make::tokens::literal`.

## Integration Points
- Consumed by doc rendering, highlighting, diagnostics, assists, and semantic token/literal handling.
- `traits.rs` doc-comment iterators depend on `Comment::is_doc` and `doc_comment`.
- `node_ext.rs` and other syntax helpers can cast generated tokens, then use these extensions for interpreted text.
- `make.rs` token constructors support tests and consumers that need synthetic literal tokens.

## Risks
- Prefix order in `CommentKind::BY_PREFIX` is significant; reordering can misclassify doc comments.
- Quote detection uses first and last double quote, so malformed literals return `None` or error paths rather than full validation.
- C-string `IsString::unescape` intentionally returns placeholder chars for highlighting ranges, not semantic values.
- Numeric suffix splitting is lexical and must track Rust literal grammar changes.
- Raw string detection is prefix-based and depends on generated token text preserving literal spelling.

## Test/Build Signals
- The local tests cover float suffixes/values, int suffixes/values, and string escape behavior.
- Additional signals should include byte string, C string, char, byte, raw string, doc-comment, and whitespace edge cases.
- Changes in `rustc_literal_escaper` APIs or Rust literal grammar will surface as build failures or literal test regressions.
