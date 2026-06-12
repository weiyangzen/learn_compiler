# Research: sources/rust/compiler/rustc_parse/src/lib.rs

## Purpose

This file is the main public interface for `rustc_parse`. It exposes parser construction from source strings and files, token-stream production, parser sub-entry execution, fake token stream generation for AST nodes, and UTF-8 input diagnostics. It also enforces Unicode-version consistency across lexer-related dependencies.

## Important APIs and Data Structures

- `MACRO_ARGUMENTS` names macro-argument subparser contexts.
- `unwrap_or_emit_fatal` emits buffered diagnostics from parser construction and aborts on failure.
- `new_parser_from_source_str` creates a `SourceFile` from a string and returns a `Parser`.
- `new_parser_from_file` loads a file through the source map and reports read or UTF-8 errors.
- `utf8_error` enriches file-read failures with precise invalid UTF-8 diagnostics.
- `source_str_to_stream` and `source_file_to_stream` produce `TokenStream`s through the lexer.
- `parse_in` runs a caller-provided subparser over a token stream and requires EOF afterward.
- `fake_token_stream_for_item`, `fake_token_stream_for_foreign_item`, and `fake_token_stream_for_crate` pretty-print AST nodes and re-lex them with an override span.
- The const block compares `UNICODE_VERSION` values from `rustc_lexer`, `rustc_span`, `unicode_normalization`, and `unicode_width`.

## Control Flow

Parser construction flows through `new_parser_from_source_str` or `new_parser_from_file` into `new_parser_from_source_file`. `new_parser_from_source_file` calls `source_file_to_stream`, builds a `Parser::new`, and adjusts the EOF token span to the source end when the stream is empty.

File parsing uses `SourceMap::load_file`. On failure, it creates a fatal diagnostic, optionally reads bytes directly to identify invalid UTF-8, attaches the caller span if provided, and emits. UTF-8 diagnostics convert the bytes lossily into a source file, compute a normalized byte position, and attach either a note or span label depending on whether a caller span already exists.

Token-stream production validates that `SourceFile::src` exists, then delegates to `lexer::lex_token_trees` with the start position, optional override span, and `StripTokens` policy. `source_str_to_stream` strips shebangs only and explicitly does not strip frontmatter.

`parse_in` creates a parser with an optional subparser name, invokes a callback, then errors if tokens remain before EOF.

## Dependencies

- `parser::Parser` is the parser object constructed by this crate interface.
- `lexer::lex_token_trees` and `lexer::StripTokens` provide tokenization.
- `rustc_session::parse::ParseSess` supplies diagnostics, source maps, and attribute IDs.
- `rustc_span::{FileName, SourceFile, Span}` and `SourceMap` manage source identity and positions.
- `rustc_ast`, `rustc_ast::tokenstream::TokenStream`, and `rustc_ast_pretty::pprust` support AST token generation.
- `rustc_errors::{Diag, FatalError, PResult, EmissionGuarantee}` define parser result and fatal-error behavior.

## Integration Points

This module is the entry point for all callers that need a parser or token stream. It connects file loading, source-map registration, lexer token trees, parser initialization, diagnostic fatal handling, and AST pretty-print re-tokenization for macro-related use cases. Its Unicode const check protects the lexer and diagnostic modules that rely on consistent Unicode classification, normalization, and width behavior.

## Risks

- The contract for `Result<Parser, Vec<Diag>>` requires callers to consume diagnostics. Dropped diagnostics can panic elsewhere.
- `source_file_to_stream` assumes `SourceFile::src` is available; missing source triggers a compiler bug.
- `utf8_error` must avoid out-of-bounds spans after lossy UTF-8 conversion, which is why it checks `normalized_source_len`.
- Fake token streams are reconstructed from pretty-printed AST, so they preserve a macro-facing token stream shape but are not original source text.
- Frontmatter stripping is intentionally not enabled here because the comments indicate edition-breaking concerns.

## Test and Build Signals

There are no inline tests. Build signals include the crate-level feature gates and compile-time Unicode-version assertions. Functional coverage should come from parser construction tests, file-load diagnostics, UTF-8 UI tests, token-stream lexing tests, `parse_in` callers, and macro/derive paths that require fake token streams for items, foreign items, and crates.
