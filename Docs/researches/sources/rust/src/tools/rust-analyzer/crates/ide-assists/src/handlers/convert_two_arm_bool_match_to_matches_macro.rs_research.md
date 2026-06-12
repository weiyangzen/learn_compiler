# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_two_arm_bool_match_to_matches_macro.rs

## Purpose
Implements `convert_two_arm_bool_match_to_matches_macro`, which turns simple two-arm boolean matches into `matches!` or `!matches!` macro calls.

## Important APIs/Data Structures
The entry point inspects an `ast::MatchExpr` and its first two `ast::MatchArm` values. `ArmBodyExpression` classifies arm bodies as literal booleans or non-literal boolean expressions. `is_bool_literal_expr` uses semantic type information to allow a boolean expression in the first arm when the second arm is literal false.

## Control Flow
The assist requires exactly two arms. It classifies both bodies and accepts three patterns: `true` then `false`, `false` then `true`, or a boolean expression then `false`. It builds the macro pattern from the first arm's pattern and optional guard. For the expression-body case, it appends the body as an extra guard condition, using `&&` when a guard already exists and `if` otherwise. The whole match expression is replaced with `matches!(scrutinee, pattern)` or its negation.

## Dependencies
The handler uses `hir::Semantics`, `RootDatabase`, `stdx::format_to`, syntax AST nodes, and the assist infrastructure. It relies on `ctx.sema.type_of_expr` for non-literal boolean expression detection.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_two_arm_bool_match_to_matches_macro")`. It uses `ctx.sema.original_range` for the replacement target, allowing the edit to map back to original source ranges.

## Risks
Only the first arm's pattern is represented in the resulting macro, so accepted forms are limited to cases where the second arm is the complementary fallback. The transformation assumes no semantic difference from moving a first-arm boolean expression into a match guard. It does not attempt to simplify or parenthesize complex expressions beyond string formatting.

## Test/Build Signals
Tests cover non-applicability outside the match range, non-two-arm matches, both-true and both-false arms, simple positive and inverted conversions, guards, enum patterns, and boolean-expression first arms.
