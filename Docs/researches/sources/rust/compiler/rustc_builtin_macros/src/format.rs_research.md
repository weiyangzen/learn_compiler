# Research: sources/rust/compiler/rustc_builtin_macros/src/format.rs

## Purpose
This file implements `format_args!`, `const_format_args!`, and `format_args_nl!` expansion. It parses macro invocation arguments, parses the Rust format string, resolves positional/named/implicit references, emits diagnostics for invalid or unused arguments, and returns an AST `ExprKind::FormatArgs`.

## Important APIs/data structures
Entry points are `expand_format_args` and `expand_format_args_nl`, both delegating to `expand_format_args_impl`. `MacroInput` carries the format expression, collected `FormatArguments`, and whether implicit capture is allowed. `PositionUsedAs` classifies placeholder, precision, and width references for diagnostics. The output uses `rustc_ast::FormatArgs`, `FormatArgsPiece`, `FormatPlaceholder`, `FormatOptions`, `FormatArgument`, and `FormatCount`.

## Control flow
`parse_args` parses the first format expression and subsequent positional or `name = expr` arguments, rejecting positional arguments after named ones. `make_format_args` eagerly extracts the format string, optionally appends a newline, invokes `rustc_parse_format::Parser`, maps parser errors into structured diagnostics, resolves each parsed piece to AST placeholders/literals, tracks explicit argument use, handles implicit identifier capture, reports invalid references, emits unused/redundant argument diagnostics, and buffers the named-argument-used-positionally lint. `expand_format_args_impl` wraps the completed `FormatArgs` in an expression or returns a dummy expression on failure.

## Dependencies
The module depends on `rustc_parse_format` for Rust format-string parsing, `crate::util::expr_to_spanned_string` for eager string extraction, `crate::format_foreign` for printf/shell-format suggestions, `crate::errors` for diagnostics, and rustc AST/error/lint infrastructure. It also uses source snippets for suggestions and span conversion from inner format-string ranges to source spans.

## Integration points
`lib.rs` registers this module for `format_args`, `const_format_args`, and `format_args_nl`. Later lowering in `rustc_ast_lowering` consumes the produced `FormatArgs` and builds `core::fmt::Arguments`. The foreign-format suggestion path integrates with `format_foreign.rs` only when many explicit arguments are unused.

## Risks
This is high-risk compiler frontend code: span math must handle raw/cooked strings, macro-expanded format strings, multi-byte characters, and newline-appending behavior. Argument resolution must preserve Rust's implicit capture hygiene rules and avoid noisy follow-on diagnostics. Machine-applicable suggestions for format strings and unused arguments must be precise.

## Test/build signals
No in-file tests exist. Rustc UI tests for formatting macros, implicit capture, unused arguments, invalid placeholders, foreign-format suggestions, raw strings, named arguments used positionally, and newline behavior are the primary validation. Crate compilation verifies the AST field mappings against `rustc_ast`.
