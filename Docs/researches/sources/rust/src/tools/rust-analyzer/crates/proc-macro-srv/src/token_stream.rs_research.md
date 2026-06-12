# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/token_stream.rs

## Purpose
This file implements the proc-macro server's `TokenStream<S>` representation, conversion from Rust source text into token trees, and formatting/debug rendering back out of token trees. It is the local bridge between `rustc_lexer` tokens and the server bridge types used for proc-macro execution.

## Important APIs and Data Structures
- `TokenStream<S>` wraps `Arc<Vec<TokenTree<S>>>`, making token streams cheap to clone while allowing copy-on-write mutation through `Arc::make_mut`.
- `SpanLike` abstracts span derivation for tests and real spans. Implementations exist for `SpanId`, `()`, and `crate::Span`.
- `TokenStream::from_str` tokenizes source text into `TokenTree::{Group, Punct, Ident, Literal}` while deriving ranged spans.
- `TokenStream::iter`, `TokenStreamIter`, `as_single_group`, `push_tree`, and `push_stream` provide the internal stream API.
- `literal_from_lexer` maps `rustc_lexer::LiteralKind` into bridge `LitKind`, interned literal text, optional suffix, and span.
- `literal_to_string`, `Display`, and `Debug` produce Rust-like output and structured diagnostic output.

## Control Flow
Parsing starts with a synthetic delimiter-none group and walks `rustc_lexer::tokenize` output while tracking byte offsets. Opening delimiters push a new group; closing delimiters validate the expected delimiter, pop the group, and append a `Group` token with `DelimSpan` for open, close, and entire ranges. Whitespace and non-doc comments are skipped. Doc comments are rewritten into `#[doc = "..."]` token trees, with inner docs adding `!`. Identifiers, raw identifiers, lifetimes, punctuation, guarded string prefixes, and literals are converted into bridge tokens. At EOF the stack must contain only the root group, otherwise an error is returned.

Formatting walks the token stream in order, using each punctuation token's `joint` flag and literal kind rules to decide whether to emit whitespace before the next token. Debug formatting recursively prints token kind, spans, delimiters, raw identifiers, literal kinds, symbols, and suffixes.

## Dependencies
The implementation depends on `rustc_lexer` for lexical tokenization and literal classification, `rustc_proc_macro::Delimiter` for delimiter compatibility, `intern::Symbol` for interned token text, and bridge token types from `crate::bridge`. Real span derivation depends on `span::TextRange` and `span::TextSize`.

## Integration Points
This file feeds the proc-macro bridge with token streams that approximate compiler proc-macro token behavior. `literal_from_lexer` and `literal_to_string` are reusable helpers for literal conversion. `SpanLike` allows the same parser to run in tests without concrete span infrastructure while preserving real range data for `crate::Span`.

## Risks
Joint punctuation detection is heuristic and depends on the next lexer token category, so mistakes can change token gluing semantics for macro inputs. Doc comment rewriting must preserve escaped text and inner/outer style. Delimiter mismatch errors are user-visible parse failures. Edition-sensitive lexer behavior is noted as incomplete for guarded string prefixes because the proc-macro server currently lacks edition context.

## Test and Build Signals
The file includes `ts_to_string`, which checks stringification of groups, punctuation, literals, raw strings, and lifetime-like input. Broader validation likely comes from proc-macro server tests and rust-analyzer macro expansion behavior. Build signals include successful compilation against the bridge token definitions and `rustc_lexer` token kind exhaustiveness.
