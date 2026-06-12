# Research: sources/rust/compiler/rustc_builtin_macros/src/util.rs

## Purpose
This file provides shared helper functions for built-in macro expanders. It validates built-in attribute syntax, warns on duplicate macro attributes, parses token trees into expressions, eagerly expands expressions when needed, and extracts string literals with structured diagnostics.

## Important APIs/data structures
Key APIs are `check_builtin_macro_attribute`, `warn_on_duplicate_attribute`, `expr_to_spanned_string`, `expr_to_string`, `check_zero_tts`, `parse_expr`, `get_single_str_from_tts`, `get_single_str_spanned_from_tts`, `get_single_expr_from_tts`, and `get_exprs_from_tts`. `ExprToSpannedString` carries the cooked symbol, string style, source span, and uncooked literal symbol. `ExprToSpannedStringResult` distinguishes non-string expressions from fatal literal/AST errors.

## Control flow
Attribute helpers validate meta-item templates or buffer duplicate-attribute lints. String extraction first checks whether nested macro expansion should retry, then fully expands the expression and accepts only string literals, producing byte-string removal suggestions or literal errors when appropriate. Token-tree parsers build parser instances from macro input, parse comma-separated expressions, eager-expand accessible macro calls, and emit count/comma diagnostics.

## Dependencies
The module depends on AST tokens/attributes/meta-items, `rustc_attr_parsing::validate_attr`, parser APIs, `rustc_expand` expansion fragments, literal error reporting, lint definitions, and diagnostics from `crate::errors`.

## Integration points
This is a shared utility layer for many sibling modules, including `env.rs`, `source_util.rs`, `format.rs`, `test.rs`, and `global_allocator.rs`. The retry behavior integrates with expansion ordering when a string argument is produced by another macro such as `concat!`.

## Risks
Retry versus eager expansion behavior is subtle: expanding too early or too late can break macro accessibility and diagnostics. String-literal diagnostics are widely reused, so changes can affect many built-in macros. Duplicate attribute linting depends on picking the right `Annotatable` attribute list and expansion lint node.

## Test/build signals
Signals are indirect through tests for macros that use these helpers: include/env/string-format argument parsing, duplicate attribute linting, zero-argument macros, comma recovery, and eager expansion of string-producing macros. Crate compilation validates shared helper signatures.
