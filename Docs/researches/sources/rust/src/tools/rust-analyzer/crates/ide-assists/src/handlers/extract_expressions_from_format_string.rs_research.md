# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/extract_expressions_from_format_string.rs

## Purpose

This file implements `extract_expressions_from_format_string`, an assist that moves inline expressions out of Rust format strings and into explicit macro arguments. For example, `print!("{var} {x + 1}")` becomes `print!("{var} {}", x + 1)`. It preserves existing explicit arguments and can insert snippet placeholders for missing positional arguments.

## Important APIs and Data Structures

The entry point is `pub(crate) fn extract_expressions_from_format_string`. It uses `ctx.find_token_at_offset::<ast::String>()` to find a string literal, verifies it belongs to a macro token tree, and calls `ctx.sema.as_format_args_parts` to ensure the string is actually parsed as format arguments.

The core parser is `parse_format_exprs` from `ide_db::syntax_helpers::format_string_exprs`, which returns a rewritten format literal and a list of `Arg` values. `Arg::Expr` represents extracted inline expressions, `Arg::Placeholder` represents `{}` placeholders that should map to existing macro arguments or new `_` placeholders, and `Arg::Ident` represents captured identifiers left in the format string.

`format_str_index` locates the original format-string token inside the macro token-tree token stream. The edit builder uses `SyntaxFactory`, raw `NodeOrToken<TokenTree, SyntaxToken>` lists, and `utils::tt_from_syntax` to reconstruct macro token-tree contents.

## Control Flow

The assist finds the string literal, gets its parent `TokenTree`, records the macro delimiter kind, verifies format-args semantics, then parses the literal. If no arguments need extraction, it returns no assist. The assist kind is `QuickFix` when at least one inline expression is extracted and `RefactorExtract` when only placeholders are being normalized.

During edit construction, it collects raw macro token-tree elements, splits around the format string, and extracts existing arguments after the format literal by splitting on commas and trimming leading/trailing whitespace tokens. It then starts a new token-tree with the original prefix tokens plus the rewritten format literal.

For each parsed argument, expression and placeholder arguments cause a comma-space separator to be appended. `Arg::Expr` is parsed as an `ast::Expr` using the current edition and converted into token-tree form. `Arg::Placeholder` consumes an existing macro argument when available, otherwise inserts `_` and records its position for snippet annotation. `Arg::Ident` is left as an in-format captured identifier and does not add a macro argument. Finally, the macro token tree is replaced, snippet placeholders are added over generated `_` arguments when supported, and a final tabstop is placed after the format literal.

## Dependencies

The file depends on the format-string parser helper in `ide_db`, assist IDs and kinds, syntax token-tree APIs, `itertools::Itertools`, and shared assist utilities for converting syntax into token-tree fragments. Snippet support depends on `ctx.config.snippet_cap` and edit annotations produced by the assist builder.

## Integration Points

The assist integrates with Rust macro calls that use format arguments, including `print!` and `write!`, by operating on the macro token tree rather than a function-call AST. It uses semantic format-args detection before editing, preventing application to arbitrary strings. It also integrates with existing argument lists so positional `{}` placeholders keep their old arguments when possible.

Snippet integration gives generated `_` placeholders editable tabstops while preserving a final cursor/tabstop after the format literal. Edition-aware expression parsing matters for extracted expressions that use syntax affected by edition rules.

## Risks

The token splitting logic treats top-level comma tokens as argument separators inside the token-tree slice. Nested token trees are preserved as `NodeOrToken::Node`, so common nested macro arguments are supported, but unusual macro token layouts or malformed commas can stress the heuristic. `format_str_index` falls back to `0` if the literal is not found, which is defensive but could produce poor edits if earlier invariants change.

Expression extraction depends on `parse_format_exprs` accurately distinguishing inline expressions, captured identifiers, placeholders, escapes, and format specifiers. The assist reparses extracted expression strings; parser failures are not explicitly handled in the edit closure.

## Test and Build Signals

Tests cover middle and trailing extracted expressions, `write!`, single arguments, multiple placeholders with snippet placeholders, improper trailing commas, nested token trees like `stringify!(...)`, identifier captures that should stay in the format string, escaped literals, and behavior without snippet capability. Build health depends on the format-string expression parser, token-tree reconstruction, and snippet annotation offsets remaining in sync with constructed token positions.
