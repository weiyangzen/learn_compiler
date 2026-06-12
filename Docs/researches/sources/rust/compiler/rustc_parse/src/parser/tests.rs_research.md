# Research: sources/rust/compiler/rustc_parse/src/parser/tests.rs

## Purpose

`tests.rs` contains unit tests and helper infrastructure for `rustc_parse` parser behavior. It builds parsers from source strings, captures diagnostics, compares rendered snippets, checks token stream construction, validates item/expression parsing, verifies pattern identifier spans, and exercises parser lookahead and whitespace-pattern utilities.

## Important APIs and Data Structures

- Parser construction helpers include `filename`, `string_to_parser`, `string_to_stream`, `parse_item_from_source_str`, `string_to_expr`, and `string_to_item`.
- Diagnostic test helpers include `create_test_handler`, `with_error_checking_parse`, and `with_expected_parse_error`.
- Snippet layout testing uses `test_harness`, `Position`, `SpanLabel`, `Shared<T: Write>`, `make_span`, `make_pos`, and many tests that feed `MultiSpan` labels into `AnnotateSnippetEmitter`.
- Token stream tests use `TokenStream`, `TokenTree`, `Delimiter`, `DelimSpan`, `DelimSpacing`, `Spacing`, and concrete `Token` values.
- AST checks use `item_to_string`, `visit::Visitor`, `PatKind`, `Span`, `BytePos`, `Symbol`, and `assert_matches`.

## Control Flow

The file starts by defining parser and diagnostic harness utilities. `with_error_checking_parse` creates a parser from a source string, runs a supplied parser callback, unwraps the parse result, and aborts if diagnostics were emitted. `with_expected_parse_error` creates an ASCII diagnostic emitter backed by a shared buffer, runs a parser callback, and asserts that captured output contains an expected diagnostic fragment.

The first large group of tests exercises multiline snippet rendering behavior with overlapping primary/secondary labels, notes, empty messages, long snippets, and indentation. These use `test_harness` to map textual positions to spans and compare emitted diagnostic output.

The later parser tests build parsers or token streams from source strings. They check a bad path expression diagnostic, token-tree conversion for `macro_rules!` and function bodies, `use` and `extern crate` round-tripping through pretty printing, pattern identifier spans for `self` receiver forms, basic expression parsing, attributes in function bodies, CRLF doc-comment normalization, macro delimiter spans, lookahead behavior in outer and nested token streams, debug lookahead formatting, string-source module loading, and pattern whitespace matching.

## Dependencies

This file depends on parser crate entry points `new_parser_from_source_str`, `source_str_to_stream`, and `unwrap_or_emit_fatal`; `Parser`, `ForceCollect`, and `AllowConstBlockItems`; lexer token stripping; `rustc_ast`, tokenstream, visitor, and pretty-printing APIs; `rustc_errors` diagnostic context and annotate-snippet emitter; `rustc_session::parse::ParseSess`; `rustc_span` source maps, file names, spans, symbols, and session-global setup; and standard I/O, path, synchronization, assertion, and string utilities.

## Integration Points

The tests exercise code from `mod.rs`, `expr.rs`, `item.rs`, `stmt.rs`, `pat.rs`, `path.rs`, token stream handling, lexer integration, source-map span conversion, and diagnostic rendering. `string_to_parser` is the local bridge from raw source to a `Parser`, while `parse_item_from_source_str` verifies item parsing used by downstream compiler phases. Pattern span tests specifically validate the interaction between function parameter parsing and `pat.rs`. Lookahead tests validate token cursor behavior that many parser recovery paths depend on.

## Risks

The tests assert exact or substring diagnostic output, debug formatting, and precise byte spans; those are intentionally brittle when diagnostic rendering, token spacing, or parser recovery changes. Because helpers unwrap parse results and call `abort_if_errors`, unexpected warning-to-error behavior can fail broad tests. Unicode whitespace tests deliberately distinguish Pattern_White_Space from other Unicode whitespace, so changing whitespace matching can affect parser test semantics. Token stream spacing expectations can regress if lexer spacing or delimiter handling changes.

## Test and Build Signals

The file is itself a test signal for the parser crate. Passing signals include stable annotate-snippet output, successful item/expression parsing from strings, exact token tree spacing and delimiter spans, correct CRLF doc comment normalization, correct pattern identifier spans for receiver forms, bounded and correct lookahead beyond EOF and inside nested streams, and expected behavior for `matches_codepattern` with ASCII and selected Unicode whitespace.
