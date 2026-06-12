# Research: sources/rust/src/tools/rustfmt/src/expr.rs

## Purpose

This file is rustfmt's central expression rewriting module. It implements `Rewrite` for `rustc_ast::ast::Expr` and `ast::Block`, dispatches nearly every `ast::ExprKind` to specialized formatting logic, and provides shared helpers for literals, calls, arrays, tuples, blocks, control-flow expressions, assignments, struct literals, indexing, ranges, unary forms, and several expression classification predicates.

The module is also a bridge between AST-aware formatting and lower-level layout utilities. It converts Rust AST nodes into strings constrained by `Shape`, `Config`, comment preservation, skipped ranges, list formatting tactics, and overflow heuristics.

## Important APIs/Data Structures

- `impl Rewrite for ast::Expr`: delegates all expression rewriting to `format_expr`.
- `ExprType`: distinguishes `Statement` from `SubExpression`, mainly to reserve semicolon width and choose block/control-flow layout behavior.
- `format_expr`: the main dispatcher over `ast::ExprKind`.
- `rewrite_array`, `rewrite_call`, `rewrite_tuple`: wrappers around overflow list formatting for bracketed, parenthesized, and argument-like layouts.
- `rewrite_block`, `rewrite_block_with_visitor`, `rewrite_let_else_block`: block formatting entry points, using `FmtVisitor` for statement bodies.
- `ControlFlow`: internal representation for `if`, `while`, `for`, and `loop`, including condition, pattern, label, block, else branch, keyword, and layout flags.
- `rewrite_cond`, `rewrite_else_kw_with_comments`: public helpers used by other rustfmt modules to format control-flow conditions and else separators.
- Block predicates: `is_simple_block`, `is_simple_block_stmt`, `is_empty_block`, `stmt_is_expr`, `is_unsafe_block`, `block_contains_comment`.
- Literal APIs: `lit_ends_in_dot`, `float_lit_ends_in_dot`, `rewrite_literal`, `rewrite_int_lit`, `rewrite_float_lit`, `parse_float_symbol`.
- Assignment APIs: `RhsAssignKind`, `RhsTactics`, `rewrite_assign_rhs`, `rewrite_assign_rhs_expr`, `rewrite_assign_rhs_with`, `rewrite_assign_rhs_with_comments`, `prefer_next_line`.
- Struct literal APIs: `rewrite_field`, `wrap_struct_field`, `struct_lit_field_separator`.
- Expression classifiers: `is_simple_expr`, `is_every_expr_simple`, `can_be_overflowed_expr`, `is_nested_call`, `is_method_call`, `span_ends_with_comma`.

## Control Flow

`format_expr` first skips expressions outside configured file-line ranges and preserves any `#[rustfmt::skip]` expression verbatim. It adjusts statement width for semicolons, then matches on `ast::ExprKind`.

Simple literals are routed through `rewrite_literal`; calls, arrays, tuples, repeats, and struct literals go through list/overflow formatters; binary, cast, and assignment-like expressions use pair or RHS assignment helpers; field/method/try/await/postfix forms are delegated to chain rewriting. Blocks and control-flow expressions are special because they may contain nested statements and comments, so the code constructs block prefixes, tries empty or single-line forms, and otherwise creates a `FmtVisitor` to format the body.

Control-flow expressions are normalized through `to_control_flow`. `ControlFlow::rewrite_cond` handles labels, `let` patterns, keyword-to-condition comments, brace placement, and optional single-line `if { } else { }`. `ControlFlow::rewrite_result` then formats the main block, recursively handles `else if` chains, and formats final `else` expressions with comment-aware separator logic.

Assignment formatting builds a left side ending in the operator, attempts same-line RHS formatting, then retries on a new indented line according to `RhsTactics`. `choose_rhs` chooses between original and next-line renderings based on fit, newline count, delimiter shape, and overflow policy.

## Dependencies

This file depends heavily on rustfmt internal modules:

- `rewrite::{Rewrite, RewriteContext, RewriteError, RewriteResult}` for the common rewriting contract.
- `shape::{Shape, Indent}` for width and indentation budgets.
- `lists`, `overflow`, `pairs`, and `vertical` for list, tuple, call, pair, struct, and alignment formatting.
- `comment` helpers for missing-comment recovery and comment-aware scanning.
- `stmt`, `closures`, `chains`, `matches`, `macros`, `types`, and `string` for specialized AST subdomains.
- `config` enums and options including `ControlBraceStyle`, `IndentStyle`, `FloatLiteralTrailingZero`, `HexLiteralCase`, and `StyleEdition`.
- `rustc_ast`, `rustc_span`, and token/literal AST types from the compiler.

## Integration Points

`FmtVisitor` calls into this module whenever expressions or blocks need formatting. Other modules use helpers here for shared expression layout, including assignment RHS formatting, block classification, control-flow condition rewriting, tuple and call formatting, and struct literal field formatting.

The module updates `RewriteContext` state indirectly when formatting nested blocks: `rewrite_block_with_visitor` merges skipped ranges from the nested visitor back into the parent context. It also respects macro context through `context.inside_macro()`, preserving trailing comma behavior that could affect macro semantics.

## Risks

- `format_expr` is a large dispatch table, so new `ast::ExprKind` variants or changed AST shapes can silently fall into `Unknown` handling or need explicit formatting decisions.
- Comment recovery is span-sensitive. Incorrect spans between keywords, conditions, blocks, attributes, and delimiters can lose or duplicate comments.
- Macro formatting is conservative but fragile: adding/removing trailing separators can change macro input tokens.
- Width calculations mix byte spans, Unicode display width, indentation offsets, and first-line/last-line heuristics; regressions may only appear in edge cases.
- Float literal parsing assumes the compiler has already validated the literal. The regex intentionally accepts some invalid forms, so callers must maintain that precondition.
- `rewrite_single_line_block` and single-line `if/else` logic can change readability or semantics if simple-block detection misses attributes/comments.

## Test/Build Signals

The file includes unit tests for `last_line_offsetted`, `parse_float_symbol`, underscore-containing float parsing, and `float_lit_ends_in_dot`. Broader behavioral coverage is likely through rustfmt formatting suites that exercise expression snapshots. Build signals include successful compilation against current `rustc_ast` variants and rustfmt regression tests for comments, macro calls, ranges, control-flow brace style, struct literal alignment, tuple/call overflow, and literal normalization.
