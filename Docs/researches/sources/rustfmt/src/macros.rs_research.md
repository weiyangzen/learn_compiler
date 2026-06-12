# Research: sources/rustfmt/src/macros.rs

## Purpose

`macros.rs` formats macro invocations and macro definitions. It handles list-like macro calls as calls or arrays, special-cases `vec!`, `try!`, and `lazy_static!`, preserves unsupported brace-style macro bodies, parses macro-definition matchers and branches, and formats macro bodies by substituting metavariables before feeding them through rustfmt's snippet formatters.

## Important APIs/data structures

- `MacroPosition` records whether a macro appears as an item, statement, expression, or pattern; item position controls semicolon emission and fallback behavior.
- `MacroArg` wraps parsed macro-call arguments as expressions, types, patterns, items, or keywords and implements `Rewrite`.
- `rewrite_macro` is the guarded public entry point for macro calls. It honors skip configuration, enters macro context, catches panics, records macro rewrite failure, and delegates to `rewrite_macro_inner`.
- `rewrite_macro_inner` chooses delimiter style, handles empty macros, `lazy_static!`, parse failure fallback, item-only macro contents, parenthesized call formatting, bracket array formatting, vec-repeat syntax, and brace-body preservation.
- `rewrite_macro_def` formats `macro_rules!` and macro 2.0 definitions by parsing branches and rendering them as a list.
- `MacroArgKind`, `ParsedMacroArg`, and `MacroArgParser` parse and rewrite macro-definition matcher tokens, including metavariables, repeats, delimiters, separators, and miscellaneous tokens.
- `MacroParser` and `MacroBranch` parse macro-definition branches shaped like matcher `=>` body.
- `replace_names` and `register_metavariable` temporarily rename `$var` metavariables to parseable identifiers for body formatting.
- `format_lazy_static` formats recognized `lazy_static!` static-ref declarations.
- `rewrite_macro_with_items` formats macro invocations whose parsed arguments are all Rust items.

## Control flow

Macro-call formatting begins with skip checks and `context.enter_macro`. Panics and rewrite errors are converted into macro failure state. Inner formatting optionally converts `try!(expr)` into an AST try expression when configured, detects the original delimiter from source text, forces `vec!` to bracket style for top-level calls, and handles empty token streams directly.

For list-like macros, `parse_macro_args` returns typed arguments plus vec-repeat and trailing-comma flags. Parenthesized macros use `overflow::rewrite_with_parens`; bracket macros use `rewrite_array`; `vec![a; b]` and `vec!(a; b)` go through `handle_vec_semi`; brace macros preserve the body with normalized indentation instead of parsing arbitrary syntax. If parsing fails, `return_macro_parse_failure_fallback` marks macro failure and either preserves block-like indentation or records skipped ranges and returns the original snippet.

Macro definitions are parsed branch-by-branch. `rewrite_macro_def` builds the header, decides whether multi-branch formatting is needed, itemizes branches, writes them with `ListFormatting`, and falls back to the original snippet on branch rewrite failures. Each `MacroBranch::rewrite` formats matchers with `format_macro_args`, optionally preserves bodies if disabled by config, otherwise substitutes metavariables, tries `format_snippet` as items and `format_code_block` as statements, validates width, indents the result, reverses substitutions, and emits the branch body.

## Dependencies

The module uses rustc token streams, tokens, delimiters, AST nodes, pretty-printer helpers, spans, and identifiers. It depends on `comment` for uncommented searches and line classification, `config` for style edition and list tactics, `expr` for arrays and assignment RHS, `header` for macro definition headers, `lists` for branch lists, `overflow` for call formatting, `parse::macros` for macro-call parsing and lazy-static parsing, `rewrite` for error taxonomy, `shape`/`source_map`/`utils` for layout and source recovery, and `FmtVisitor` for item-containing macros.

## Integration points

`items.rs` and expression/statement formatters call `rewrite_macro` with the appropriate `MacroPosition`. `rewrite_macro_def` is used by item formatting for macro definitions. Macro body formatting calls crate-level `format_snippet` and `format_code_block` from `lib.rs`, so macro formatting can recursively use the regular formatter while tracking non-formatted ranges. Item-only macros instantiate `FmtVisitor` to reuse normal item formatting.

## Risks

- Macro syntax is intentionally heuristic. Unsupported matchers, repeats, or arbitrary macro bodies fall back, but fallback must not lose comments or semicolons.
- `replace_names` can collide with existing identifiers; the code bails if substituted names appear in the original body, but edge cases remain expensive and fragile.
- Panic catching protects callers but collapses diverse macro failures into generic macro failure state.
- `format_macro_args` spacing rules are token-based and described as sketchy; punctuation changes in rustc tokenization can change output.
- Forced bracket formatting for `vec!` changes delimiter style unless nested, so delimiter detection and original-style tracking must stay correct.
- `lazy_static!` formatting only applies when there are no comments and parsing succeeds; otherwise behavior falls back to generic macro parsing.

## Test/build signals

There are no local tests in this file. Relevant signals are rustfmt suites for macro calls, `vec!`, `try!` shorthand, macro definitions, macro matcher formatting, comments in macros, lazy_static formatting, skipped macros, and panic-safe fallback. Build compatibility is sensitive to rustc token/tokenstream APIs and AST macro-definition representation.
