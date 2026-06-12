# Research: sources/rustfmt/src/expr.rs

## Purpose

This file is rustfmt's central expression rewriting module. It implements `Rewrite` for `rustc_ast::ast::Expr` and dispatches nearly every `ast::ExprKind` into a formatting strategy: literals, arrays, calls, tuples, blocks, control-flow expressions, matches, paths, assignments, ranges, macros, try blocks, generators, and fallback snippet-preserving cases. It also contains shared helpers for blocks, fields, tuples, right-hand-side assignment placement, literal normalization, simple-expression classification, and comment-sensitive expression layout.

## Important APIs and Data Structures

- `ExprType` distinguishes statement-position expressions from subexpressions, mainly to reserve width for semicolons and control single-line block behavior.
- `format_expr` is the main dispatcher used by the `Rewrite` implementation for `ast::Expr`.
- Literal helpers include `lit_ends_in_dot`, `float_lit_ends_in_dot`, `rewrite_literal`, `rewrite_int_lit`, `rewrite_float_lit`, and the `FloatSymbolParts` parser used by float trailing-zero policy.
- Block helpers include `rewrite_block_with_visitor`, `rewrite_let_else_block`, `rewrite_cond`, `is_simple_block`, `is_simple_block_stmt`, `is_empty_block`, `stmt_is_expr`, and `is_unsafe_block`.
- `ControlFlow<'a>` abstracts `if`, `while`, `for`, and `loop` formatting around keyword, condition/pattern, block, label, and else-branch data.
- List-like expression APIs include `rewrite_array`, `rewrite_call`, `rewrite_tuple`, `rewrite_paren`, `rewrite_field`, `wrap_struct_field`, and `struct_lit_field_separator`.
- Assignment layout is controlled by `RhsAssignKind`, `RhsTactics`, `rewrite_assign_rhs*`, `choose_rhs`, `shape_from_rhs_tactic`, and `prefer_next_line`.

## Control Flow

`ast::Expr::rewrite_result` calls `format_expr`, which first honors file-line ranges and `#[rustfmt::skip]`, then adjusts available width when a statement expression needs a semicolon. The dispatcher matches on `ExprKind` and delegates to specialized modules or local helpers. Chains, closures, matches, macros, pairs, paths, strings, lists, and statements are routed through their own rustfmt subsystems.

Block and control-flow formatting has a second-level flow. `to_control_flow` converts AST variants into `ControlFlow`, and `ControlFlow` decides whether to try compact single-line formatting, conditional wrapping, block rewriting, and else-branch handling. Block formatting may use `FmtVisitor` to format nested statements and then reinsert missing comments and attributes.

For assignments and `let` expressions, the left side is formatted first with reserved operator width. The RHS is attempted inline, then retried on a following line with indentation rules, and may finally allow overflow for explicitly permitted cases. Comment spans between operators and RHS expressions are passed through `combine_strs_with_missing_comments`.

## Dependencies

The module depends on `rustc_ast`, `rustc_span`, and many internal rustfmt modules: `chains`, `closures`, `comment`, `config`, `lists`, `macros`, `matches`, `overflow`, `pairs`, `rewrite`, `shape`, `source_map`, `spanned`, `stmt`, `string`, `types`, `utils`, `vertical`, and `visitor`. It uses `itertools` for iterator helpers and `tracing::debug` for diagnostic logging.

## Integration Points

This file is invoked by the general rewrite framework whenever an expression is formatted. Public crate-level helpers are reused by other formatter modules for block classification, condition extraction, tuple/call layout, struct field layout, unary formatting, and assignment RHS placement. It integrates tightly with `FmtVisitor`, which drives whole-file formatting, and with list/overflow formatting for function calls, arrays, tuples, and struct literals.

## Risks

Expression formatting has high behavioral risk because it spans almost every Rust expression form and many unstable or edition-sensitive syntax variants. Width accounting is delicate around comments, unicode width, semicolons, labels, range operators, raw strings, suffixes, and nested chains. Several branches intentionally preserve original snippets for syntax rustfmt does not rewrite, which protects correctness but may leave inconsistent formatting. The RHS selection code makes heuristic choices that can affect idempotence and line overflow behavior.

## Test and Build Signals

The file has local unit tests near the end for float literal parsing and trailing-dot behavior. Broader confidence comes from rustfmt's formatter regression suite because most expression formatting is integration-tested through complete source files rather than isolated unit tests. Build signals include successful compilation against current `rustc_ast` variants; any AST shape change or new expression kind requires updating the dispatcher.
