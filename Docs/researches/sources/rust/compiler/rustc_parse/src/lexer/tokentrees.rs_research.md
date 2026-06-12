# Research: sources/rust/compiler/rustc_parse/src/lexer/tokentrees.rs

## Purpose

This file implements token-tree lexing for `rustc_parse::lexer::Lexer`. It turns the lexer cursor stream into `rustc_ast::tokenstream::TokenStream` while preserving delimiter nesting, token spacing, glued punctuation, and delimiter diagnostics. It is the bridge between raw token production and the parser-facing token tree representation.

## Important APIs and Data Structures

- `Lexer::lex_token_trees(is_delimited)` is the main recursive entry point. It returns the spacing of the opening delimiter and a `TokenStream`, or a buffered diagnostic.
- `Lexer::lex_token_tree_open_delim(open_delim)` handles one delimited subtree, records delimiter spans, recurses into `lex_token_trees(true)`, and returns `TokenTree::Delimited`.
- `Lexer::bump()` advances normal tokens and glues adjacent tokens using `Token::glue`.
- `Lexer::bump_minimal()` advances when the caller already knows the current token kind, without glue work.
- `Lexer::calculate_spacing(next_tok)` maps adjacency to `Spacing::Joint`, `Spacing::JointHidden`, or `Spacing::Alone`.
- `Lexer::eof_err()` and `Lexer::close_delim_err()` build diagnostics for unclosed and unexpected closing delimiters.
- The code updates lexer diagnostic state: `diag_info.open_delimiters`, `unmatched_delims`, `empty_block_spans`, `matching_block_spans`, and `last_unclosed_found_span`.

## Control Flow

`lex_token_trees` first consumes the opening delimiter spacing with `bump_minimal`, then loops over the current token. Opening delimiters dispatch into `lex_token_tree_open_delim`; closing delimiters end the current delimited parse or report an unexpected close at top level; EOF either reports an unclosed delimiter for nested parses or completes top-level lexing. All other tokens are advanced with `bump` and appended as `TokenTree::Token`.

`lex_token_tree_open_delim` pushes the open delimiter onto `diag_info.open_delimiters`, recursively lexes the contents, then compares the current close delimiter with the opener. Matching closes pop the stack, record empty `{}` blocks and brace-pair spans, consume the close token, and produce a delimited tree. Mismatched closes create an `UnmatchedDelim` with optional unclosed and candidate spans, then either consume the wrong delimiter or leave it for an earlier opener. EOF inside a subtree is left for outer EOF reporting.

`bump` repeatedly fetches `next_token_from_cursor`, gluing adjacent tokens until whitespace or an ungluable token boundary is reached. This is what lets the token tree stream contain compound tokens such as `>>` rather than only single-character punctuation.

## Dependencies

- `rustc_ast::token` and `rustc_ast::tokenstream` provide tokens, delimiters, spacing, delim spans, token trees, and streams.
- `rustc_ast_pretty::pprust::token_to_string` formats unexpected delimiters for diagnostics.
- `rustc_errors::Diag` is the diagnostic result type.
- `lexer::diagnostics` supplies delimiter-specific helpers: `report_missing_open_delim`, `report_suspicious_mismatch_block`, and `same_indentation_level`.
- `super::Lexer` and `super::UnmatchedDelim` provide lexer state and delimiter-recovery records.

## Integration Points

The produced `TokenStream` is consumed by parser construction in `lib.rs` through `lexer::lex_token_trees`. Its spacing values matter later for token splitting, macro parsing, and proc-macro token preservation. The delimiter diagnostics populate state that later diagnostics can use to distinguish missing opens, unclosed delimiters, suspicious mismatches, empty blocks, and matching brace spans.

## Risks

- Delimiter recovery is intentionally conservative. Reporting only the last unclosed delimiter can avoid false positives, but it may hide deeper nesting mistakes until EOF.
- The decision to leave a wrong closing delimiter unconsumed when it matches an earlier opener is subtle; changing it could create cascaded delimiter errors.
- `Spacing::JointHidden` affects token stream fidelity. Incorrect spacing classification can change macro-token behavior even when parsing appears normal.
- Empty block tracking only records single-line `{}` blocks; this is a heuristic and should not be treated as a full semantic signal.

## Test and Build Signals

There are no local tests in this file. Build coverage is implied by `rustc_parse` compiling against `rustc_ast` tokenstream APIs and by parser/lexer tests that exercise delimiter handling, token gluing, EOF handling, and macro token streams. Diagnostic changes should be checked with parser UI tests covering mismatched delimiters, unexpected closers, unclosed delimiters, raw token spacing, and nested token trees.
