# Research: sources/rust/compiler/rustc_parse/src/lexer/mod.rs

## Purpose
This file implements the `rustc_parse` lexer wrapper that turns low-level `rustc_lexer` tokens into rich `rustc_ast` tokens and token trees, while emitting parser-facing diagnostics, lints, recovery tokens, literal validation, doc comments, frontmatter handling, and edition-specific syntax compatibility behavior.

## Important APIs/Data Structures
- `lex_token_trees` is the main entry point. It strips shebang/frontmatter as requested, initializes `Cursor` and `Lexer`, delegates to token-tree lexing, and returns either a `TokenStream` or collected diagnostics.
- `StripTokens` controls whether shebang and frontmatter are stripped before lexing: `ShebangAndFrontmatter`, `Shebang`, or `Nothing`.
- `UnmatchedDelim` records delimiter mismatch details: found delimiter, found span, optional unclosed span, and optional opening candidate span.
- `Lexer<'psess, 'src>` stores parse session, source positions, source text, `rustc_lexer::Cursor`, optional span override, non-breaking-space recovery state, last lifetime span, current token, and `TokenTreeDiagInfo`.
- `next_token_from_cursor` is the core cooking loop from `rustc_lexer::TokenKind` to `rustc_ast::token::Token`.
- Literal and diagnostic helpers include `cook_doc_comment`, `cook_lexer_literal`, `cook_quoted`, `report_raw_str_error`, `report_unterminated_block_comment`, `report_unknown_prefix`, `maybe_report_guarded_str`, `validate_frontmatter`, and Unicode text-flow lint helpers.
- `nfc_normalize` interns identifiers after NFC normalization when needed.

## Control Flow
`lex_token_trees` optionally strips a shebang, decides whether frontmatter is allowed, creates a `Cursor`, initializes `Lexer`, and calls `lexer.lex_token_trees(false)`. Afterward it converts collected unmatched delimiter state into diagnostics and returns delimiter errors before or alongside token-tree errors.

`next_token_from_cursor` repeatedly advances the cursor, updates absolute byte position, skips whitespace and non-doc comments, and cooks each low-level token. It interns identifiers, handles raw identifiers and raw lifetimes, validates invalid identifiers, tracks lifetimes for better string/char typo diagnostics, converts punctuation one-to-one, validates literals, emits Unicode and unknown-token diagnostics, and returns the cooked token with a whitespace-preceded flag.

Comment handling skips ordinary comments after linting text-direction controls, but turns doc comments into `DocComment` tokens. Unterminated block comments are fatal diagnostics with nested-comment hints.

Literal cooking validates termination, raw-string delimiter errors, invalid digits, unsupported float bases, empty exponents, suffixes, and escape errors. Quoted literals run through `rustc_literal_escaper::check_for_errors`; fatal escape errors turn the token kind into `token::Err`.

Edition-sensitive paths handle raw lifetimes, unknown prefixes from RFC 3101, C string token splitting before Rust 2021, and guarded strings/multihash reserved syntax for Rust 2024. Before the relevant edition these paths generally buffer migration lints and roll tokenization back for compatibility; at or after the edition they emit hard errors or error literals.

Frontmatter validation checks opening whitespace, infostring, bare carriage returns, closing delimiter presence, closing indentation, dash-count match, dash-count limit, and extra close-line characters, then gates the `frontmatter` feature span.

## Dependencies
- Depends on `rustc_lexer` for raw tokenization, cursor movement, literal kinds, raw string validation, frontmatter scanning, guarded-string scanning, and whitespace helpers.
- Depends on `rustc_ast` for token kinds, comments, delimiters, token streams, attributes, and Unicode text-flow character definitions.
- Depends on `rustc_errors`, `rustc_session`, and `rustc_span` for diagnostics, lints, parse session state, source positions, spans, symbols, and edition checks.
- Depends on `rustc_literal_escaper` for literal escape validation and error classification.
- Depends on local modules `diagnostics`, `tokentrees`, `unescape_error_reporting`, and `unicode_chars`.
- Depends on `crate::errors` for structured diagnostics and lint payloads.
- Uses `unicode-normalization` in `nfc_normalize` and `tracing::debug` for lexer tracing.

## Integration Points
- Provides the parser's token stream entry point through `lex_token_trees`.
- Cooperates with `lexer/tokentrees.rs` for delimiter stack management and token-tree construction.
- Writes parse-session side state such as symbol gallery entries, raw identifier spans, bad Unicode identifiers, gated frontmatter spans, buffered lints, and diagnostic emissions.
- Structured diagnostics come from `errors.rs`, while delimiter post-processing comes from `lexer/diagnostics.rs`.
- Edition behavior must match parser expectations and migration lints for Rust 2021 and Rust 2024.

## Risks
- Byte-position arithmetic must stay correct for UTF-8 slicing, spans, rollback, and suggestions. Incorrect `BytePos` math can panic or point diagnostics at wrong text.
- Some paths reset `self.pos` and `self.cursor` to split tokens for compatibility. These rollbacks are fragile around editions and prefixes.
- Fatal diagnostics for unterminated literals/comments/raw strings stop lexing; changing fatal vs recoverable behavior affects parser recovery.
- Unicode text-flow lint spans differ between comments, doc comments, and literals. Escape/removal suggestions must not corrupt source.
- Frontmatter is feature-gated and structurally validated in the lexer; mistakes can either accept invalid non-Rust text or reject valid source before parsing.
- `nbsp_is_whitespace` suppresses repeated non-breaking-space errors after the first report; changes can alter diagnostic noise.

## Test/Build Signals
- Compile signal is successful integration with `rustc_lexer`, `rustc_ast::token`, parse-session fields, and diagnostics in `errors.rs`.
- Lexer/parser UI tests should cover identifiers, raw identifiers, raw lifetimes, literals, raw strings, doc comments, comments with text-direction controls, unknown Unicode tokens, non-breaking spaces, unknown prefixes, guarded strings, C strings across editions, frontmatter, and delimiter mismatch recovery.
- Rustfix and lint tests should validate machine-applicable suggestions for reserved prefixes, guarded strings, Unicode controls, and frontmatter-related diagnostics.
- The static size assertion for `rustc_lexer::Token` on 64-bit targets is a build-time signal that low-level token size has not unexpectedly grown.
