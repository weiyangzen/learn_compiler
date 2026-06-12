# Research: sources/rust/src/tools/rustfmt/src/macros.rs

## Purpose

`macros.rs` formats macro invocations, selected well-known macros, and macro definitions. Its invocation formatter handles list-like macro arguments by parsing token trees as expressions, types, patterns, items, or keywords, while preserving unsupported macro bodies through fallback paths. Its definition formatter parses macro branches and tries to format matchers and bodies without corrupting macro metavariables.

## Important APIs and Data Structures

- `MacroPosition` records whether a macro appears as an item, statement, expression, or pattern, affecting trailing semicolons and fallback formatting.
- `MacroArg` represents parsed invocation arguments as expression, type, pattern, item, or keyword and implements `Rewrite`.
- `rewrite_macro` is the guarded public crate-internal entry point for macro calls.
- `rewrite_macro_def` formats `macro_rules!` and macros 2.0 definitions.
- `convert_try_mac` optionally converts `try!(expr)` into `expr?` when configured.
- `macro_style` detects original delimiter style from uncommented source text.
- `MacroArgKind`, `ParsedMacroArg`, and `MacroArgParser` parse and rewrite macro definition matcher tokens.
- `MacroParser`, `Macro`, and `MacroBranch` parse macro definition branches of the form matcher `=>` body.

## Control Flow

`rewrite_macro` first checks `skip_context` and then enters macro context under `catch_unwind`. Panics and rewrite errors mark `macro_rewrite_failure`. `rewrite_macro_inner` handles `try!` shorthand, determines the macro name and delimiter style, forces bracket style for `vec!` when appropriate, handles empty invocations, special-cases `lazy_static!`, and then calls `parse_macro_args`.

If parsing invocation arguments fails, `return_macro_parse_failure_fallback` marks failure and returns either a layout-preserving block-like snippet or the original skipped snippet. If all arguments are items, `rewrite_macro_with_items` runs a nested `FmtVisitor`. Parenthesized macros are formatted like function calls, bracket macros like arrays, `vec![x; n]` uses `handle_vec_semi`, and brace macros preserve the interior layout while normalizing the macro name and space before the brace.

Macro definition formatting uses `MacroParser` to split branches. Branch arguments are formatted by `format_macro_args`, which uses `MacroArgParser` and `wrap_macro_args`. Bodies are more delicate: `MacroBranch::rewrite` replaces metavariable names with parseable placeholders, tries `crate::format_snippet` and then `crate::format_code_block`, verifies width, reindents formatted lines, and substitutes original metavariables back. `format_lazy_static` parses lazy static declarations and rewrites them as static-ref assignments.

## Dependencies

This file depends on rustc token streams and token kinds, `rustc_ast_pretty::pprust`, span utilities, and panic containment. Internal dependencies include:

- `parse::macros` for invocation and `lazy_static` parsing.
- `expr`, `overflow`, and `lists` for formatting parsed macro arguments.
- `rewrite`, `shape`, `source_map`, `spanned`, `utils`, and `visitor` for core formatting.
- `comment` helpers for comment detection, character classes, and line classification.
- `lib.rs` helpers `format_snippet` and `format_code_block` for macro body formatting.

## Integration Points

`items.rs` calls `rewrite_macro` for macro items and foreign macro calls. Expression, pattern, and statement formatting use the same entry point with different `MacroPosition` values. `rewrite_macro_def` integrates with item visitor paths that encounter macro definitions. `RewriteContext` macro state prevents unsafe recursive assumptions, tracks skipped ranges, and records macro rewrite failures that later influence reports.

The file also depends on configuration flags such as `use_try_shorthand`, `format_macro_matchers`, `format_macro_bodies`, style edition, indentation mode, and macro skip lists.

## Risks

Macro formatting is intentionally heuristic. Token trees may not represent Rust expressions even when they look list-like, and macro definition bodies can contain metavariable syntax that ordinary Rust parsers reject. The placeholder substitution in `replace_names` must avoid name collisions; if a placeholder already appears in the original body, formatting is rejected. Brace-delimited invocation bodies are mostly preserved because arbitrary macro syntax is too broad to safely rewrite.

This checked-out copy shows duplicated match arms in `force_space_before`; if present in the active build, that is a compile-risk artifact. More generally, any change here can affect macro failure reporting because errors are caught, converted, and sometimes replaced by original snippets.

## Test and Build Signals

Strong tests include list-like invocations, `vec!` delimiter forcing, `vec![expr; expr]`, item-only macro arguments, brace macros with comments, skipped macros, `try!` shorthand, `lazy_static!`, macro matcher formatting, macro body formatting with metavariables, and failure fallback preserving source. Build signals should include rustfmt compilation plus UI tests that assert macro failures are reported without losing code or comments.
