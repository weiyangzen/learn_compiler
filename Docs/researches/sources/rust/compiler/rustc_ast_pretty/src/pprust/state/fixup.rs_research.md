# Research: sources/rust/compiler/rustc_ast_pretty/src/pprust/state/fixup.rs

## Purpose
This file defines the context model used by expression pretty-printing to add only the parentheses needed for parse-preserving output. It captures differences between statement, match-arm, condition, leftmost-subexpression, rightmost-subexpression, and operator-adjacent contexts.

## Important APIs and Data Structures
`FixupContext` is a copyable struct of boolean flags: `stmt`, `leftmost_subexpression_in_stmt`, `match_arm`, `leftmost_subexpression_in_match_arm`, `parenthesize_exterior_struct_lit`, `next_operator_can_begin_expr`, and `next_operator_can_continue_expr`. Constructors include `new_stmt`, `new_match_arm`, and `new_cond`. Transformer methods include `leftmost_subexpression`, `leftmost_subexpression_with_dot`, `leftmost_subexpression_with_operator`, and `rightmost_subexpression`. Query methods include `would_cause_statement_boundary`, `needs_par_as_let_scrutinee`, and `precedence`.

## Control Flow
Expression printers create an initial context based on syntactic position, then transform it while descending into subexpressions. Leftmost transformations preserve knowledge that an outer statement or match arm could terminate early. Rightmost transformations clear statement-boundary flags. `precedence` adjusts nominal precedence for jumps, closures, prefix yields, and ranges based on following operators.

## Dependencies
The file depends on `rustc_ast::{Expr, ExprKind, YieldKind}`, `rustc_ast::util::classify`, and parser helpers for expression precedence and let-scrutinee requirements.

## Integration Points
`state/expr.rs` consumes `FixupContext` for almost every recursive expression call. `state.rs` passes `new_stmt` for statements and `new_cond` for conditions. Match-arm printing uses `new_match_arm` so braced macro calls and complete expressions follow match-arm grammar rather than statement grammar.

## Risks
Small changes can silently alter pretty-printer round-trip behavior. The most sensitive cases are complete block-like expressions on the left of binary/call/member syntax, braced macro calls in statements versus match arms, exterior struct literals in let scrutinees, and valueless jumps followed by operators that can begin or continue expressions.

## Test/Build Signals
Useful tests are parser round trips for `match {} - 1;`, `m! {} - 1;`, match arms with `m! {} - 1`, `if let _ = Struct {} {}`, let chains, `return`/`break` around operators, and prefix `yield`. Build failures would usually come from AST precedence API drift, while behavioral failures show up as changed pretty-printed parse trees.
