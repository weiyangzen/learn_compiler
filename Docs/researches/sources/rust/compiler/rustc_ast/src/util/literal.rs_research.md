# Research: sources/rust/compiler/rustc_ast/src/util/literal.rs

## Purpose
This file converts lexical literal tokens into semantic AST literals and formats AST literals back into source-like strings. It handles escape decoding, raw versus cooked string styles, integer and float suffix validation, numeric base parsing, and meta-item literal conversion.

## Important APIs/Data Structures
- `escape_string_symbol`, `escape_char_symbol`, and `escape_byte_str_symbol` produce escaped display symbols.
- `LitError` reports invalid suffixes, non-decimal floats, and oversized integers.
- `ast::LitKind::from_token_lit` is the main conversion from `token::Lit` to semantic `ast::LitKind`.
- The `Display` impl for `ast::LitKind` reconstructs source-like literal text.
- `MetaItemLit::{from_token_lit, as_token_lit, from_token}` bridge token literals and attribute meta item literals.

## Control Flow
Conversion first rejects suffixes for token literal kinds that cannot have them. Byte and char literals are unescaped directly; cooked strings and byte/C strings allocate buffers only when escapes require decoding; raw strings and raw byte strings reuse or directly convert symbol content. Integer parsing strips underscores, determines base from prefixes, maps suffixes to signed/unsigned integer types, and redirects `f*` suffixes to float handling. Float parsing only permits base 10 and maps recognized float suffixes to `FloatTy`.

## Dependencies
The module depends on `rustc_literal_escaper` for escape decoding, `rustc_span` symbols and keyword symbols, `crate::ast` literal types, `crate::token`, and `tracing::debug` for numeric parsing traces.

## Integration Points
Parser literal consumption uses this conversion after lexer validation. Attribute parsing uses `MetaItemLit` conversions. Pretty-printer and diagnostics rely on `Display` and escaping helpers to render literal values safely. The token predicates in `token.rs` must stay synchronized with accepted literal starts.

## Risks
Suffix handling is subtle: token-level integer literals with float suffixes become semantic floats. Raw C strings append a NUL byte, so callers must not double-terminate. Lexer assumptions are embedded in panics for invalid escapes; changing lexer validation requires revisiting these assumptions. Numeric base and underscore stripping affect both correctness and diagnostics.

## Test/Build Signals
No direct tests are in this file. Literal parser tests, lexer escape tests, attribute/meta-item tests, and pretty-printing tests provide coverage. Debug tracing can help diagnose numeric literal conversion paths when enabled.
