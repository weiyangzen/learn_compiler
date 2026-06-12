# Research: sources/rust-clippy/clippy_lints/src/write/literal.rs

## Purpose

`write/literal.rs` provides helper logic for `PRINT_LITERAL` and `WRITE_LITERAL`. It detects string, character, and boolean literals passed through empty display placeholders and suggests moving them directly into the format string.

## Important APIs and Data Structures

- `check()` analyzes `FormatArgs` and chooses print or write lint by macro name.
- `format_arg_piece_span()` extracts placeholder spans and positional indexes.
- `relocalize_format_args_indexes()` updates remaining positional indexes after arguments are removed.
- `extract_str_literal()`, `conservative_unescape()`, and `escape_braces()` preserve string/raw-string correctness.
- `UnescapeErr` distinguishes cases that should lint without auto-fix from cases that should be ignored.

## Control Flow

The helper counts placeholder uses per argument, then scans display placeholders with default formatting. If the referenced argument is a non-expanded literal used once, it computes replacement text that respects raw versus non-raw format strings, removes the argument from the macro invocation, and records placeholder replacements. After collecting replacements, it adjusts remaining positional indexes and emits a multipart suggestion when possible.

## Dependencies

The file depends on AST `FormatArgs`, placeholder formatting structures, token literal kinds, span source text, Clippy `format_arg_removal_span`, and rustc applicability.

## Integration Points

It is invoked by the parent write lint pass for print, eprint, write, and writeln-family macros once original format arguments are available.

## Risks

Escaping rules for raw strings, braces, quotes, Unicode escapes, and char literals are delicate. The helper intentionally skips or downgrades suggestions when it cannot preserve meaning. Positional index relocalization must include width and precision arguments to avoid broken format strings.

## Test and Build Signals

Tests should cover string, raw string, char, bool, repeated args, named args, positional indexes, width/precision indexes, braces, quotes, Unicode escapes, raw format strings, and macro-expanded literals. Build signals include format-args AST stability.
