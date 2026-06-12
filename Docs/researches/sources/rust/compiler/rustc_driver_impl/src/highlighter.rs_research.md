# Research: sources/rust/compiler/rustc_driver_impl/src/highlighter.rs

## Purpose

`highlighter.rs` provides a lightweight Rust syntax highlighter for code blocks shown by `rustc --explain`.

## Important APIs/Data Structures

The public entry points are `highlight(code, buf)` and `Highlighter::{new, highlight_rustc_lexer}`. `Highlighter` tracks `prev_was_special` and `len_accum`. Static keyword/type lists and color constants choose `anstyle` styles.

## Control Flow

The highlighter strips any shebang, tokenizes the remaining source with `rustc_lexer`, slices original lexemes using accumulated byte lengths, and writes styled tokens into the provided buffer. Identifiers are colored as keywords, function-call heuristics, derive names, type-like uppercase names, or primitive types. String-like literals are green, other literals are bright red, and unrecognized tokens are dimmed.

## Dependencies

The file depends on `anstyle` for ANSI styles, `rustc_lexer::{tokenize, strip_shebang, LiteralKind}`, and `std::io::Write`.

## Integration Points

`rustc_driver_impl::show_md_content_with_pager` and `show_colored_md_content` pass this function to markdown rendering when displaying long error-code explanations.

## Risks

The function-name and type-name detection is heuristic and can color non-calls or miss calls with whitespace before `(`. The code slices by token byte lengths, so it relies on `rustc_lexer` token boundaries matching valid UTF-8 slice boundaries. It is presentation-only and should not be treated as semantic parsing.

## Test/Build Signals

Tests should verify shebang handling, keyword and primitive coloring, function name highlighting, literals, derives, comments/punctuation dimming, and valid ANSI reset output. Build success checks API compatibility with `rustc_lexer` and `anstyle`.
