# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/desugar_try_expr.rs

## Purpose
Implements `desugar_try_expr`, offering assists to replace a `?` try expression with either an explicit `match` expression or, when the `?` appears in a let initializer, a `let else` statement.

## Important APIs/Data Structures
The entry point locates an `ast::TryExpr` at a `?` token and classifies the operand type with `TryEnum`. It uses `TryEnum::happy_pattern` for `Some`/`Ok` success patterns and the helper `sad_expr` to construct `None` or `Err(...)` failure expressions. Syntax factory methods build match arms, return expressions, let-else statements, and adjusted type annotations.

## Control Flow
The handler resolves the expression before `?` and requires it to be `Option` or `Result` according to `TryEnum`. It always registers `desugar_try_expr_match`, replacing `expr?` with `match expr { Some/Ok(it) => it, None/Err(err) => return ... }`. If the try expression is directly inside a plain let statement, it also registers `desugar_try_expr_let_else`, replacing the entire let with `let Some/Ok(pat)[: adjusted type] = expr else { return ...; };`. Result let-else failure uses `todo!()` as a fill expression for the error when the original error binding is not available.

## Dependencies
Dependencies include `ide_db::ty_filter::TryEnum`, syntax AST editing and indentation helpers, `SyntaxFactory`, and assist infrastructure. The let-else form also depends on `crate::utils::expr_fill_default(ctx.config)` for configurable placeholder generation.

## Integration Points
Two assist IDs are registered from one handler: `desugar_try_expr_match` and conditionally `desugar_try_expr_let_else`. Both are current-file refactor rewrites and rely on semantic type inference to decide applicability and generated patterns.

## Risks
The let-else Result form cannot preserve the original error without a binding from `?`, so it emits a placeholder error expression. Type annotation rewriting must wrap the original success type into `Option<T>` or `Result<T, _>` correctly. The match form assumes direct `return None` or `return Err(err)`, which mirrors `?` only in simple return contexts supported by the tests.

## Test/Build Signals
Tests cover non-applicability without `?`, Option and Result match desugaring, Option and Result let-else desugaring, explicit type annotations, and label-specific assist selection through `check_assist_by_label`.
