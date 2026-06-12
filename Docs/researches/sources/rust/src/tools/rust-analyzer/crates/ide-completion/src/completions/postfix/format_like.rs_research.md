# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/postfix/format_like.rs

## Purpose

This file adds postfix completions for string literals that look like format strings. It transforms receiver strings into macro calls such as `format!`, `println!`, `eprintln!`, and `log::info!`, extracting embedded expressions into macro arguments.

## Important APIs/Data Structures

The entry point is `add_format_like_completions(acc, ctx, dot_receiver, cap, receiver_text, semi)`.

`KINDS` maps completion labels to macro names. `SNIPPET_RETURNS_NON_UNIT` marks snippets such as `format` that should not inherit an expression-statement semicolon. The implementation uses `parse_format_exprs`, `with_placeholders`, and the parent module's `build_postfix_snippet_builder` and `escape_snippet_bits`.

## Control Flow

The function first builds a postfix snippet builder over the original receiver expression. It parses the string literal text into a transformed format string plus extracted args. If parsing succeeds, it escapes snippet-sensitive characters in the output and extracted expressions, wraps args in placeholders, and emits one completion per macro kind.

When no extracted expressions exist, the generated macro call only contains the string. Otherwise, it emits the string plus joined arguments. Semicolon handling is skipped for non-unit macros like `format!`.

## Dependencies

The file depends on `ide_db::syntax_helpers::format_string_exprs` for parsing and placeholder generation, syntax AST string tokens, `SnippetCap`, and crate-local completion/context APIs.

## Integration Points

It is called from `complete_postfix` when the postfix receiver is a string literal. It reuses the same source replacement and relevance behavior as other postfix snippets.

## Risks

The main risk is malformed format-string parsing or incorrect escaping of `$` and backslashes, which can break snippets. Semicolon policy must stay aligned with expression versus statement contexts, especially because `format!` returns a value while logging/printing macros usually do not.

## Test/Build Signals

Local tests validate conversion of positional holes, identifier captures, inline expressions, no-expression strings, and log macro output. Broader postfix tests verify that these completions appear for string receivers inside the main completion pipeline.
