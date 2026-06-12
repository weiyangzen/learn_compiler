# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_match_to_let_else.rs

## Purpose
Implements the inverse refactoring for simple match initializers: it converts `let binding = match expr { success_pat => extracted, failure_pat => diverge };` into `let success_pat_with_binding = expr else { diverge };`.

## Important APIs/Data Structures
The entry point is `convert_match_to_let_else`. Helper `find_arms` classifies a two-arm match into extracting and diverging arms using semantic type information. `find_extracted_variable` verifies that the success arm body is an identity path expression bound by the success pattern. `rename_variable` uses `SyntaxEditor` to replace the extracted binding inside the arm pattern with the original `let` pattern, preserving record-field syntax when necessary.

## Control Flow
The assist only considers an `ast::LetStmt` when the cursor is on or before the let pattern. It requires the initializer to be an `ast::MatchExpr` with exactly two arms, one of which has never type. It rejects guarded extracting arms and success arms that do not return the bound variable directly. The diverging arm is rendered either as an existing simple block or as a new `{ expr }` block. During edit construction, the success pattern is rewritten to use the original let binding, or-patterns are parenthesized for let-statement grammar, and the full let statement is replaced by a let-else statement.

## Dependencies
The handler uses `ide_db::defs::{Definition, NameRefClass}` to classify extracted path references, `ctx.sema.type_of_expr` to detect diverging arms, and local source lookup to connect references back to `ast::IdentPat` names. It depends on syntax AST editing utilities and the shared assist context.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_match_to_let_else")` and performs a direct text replacement through the assist builder. It is part of the ide-assists handler suite and relies on cov-mark labels for negative-path coverage.

## Risks
The transformation is intentionally narrow. It can miss semantically equivalent matches whose success arm has a block, expression transformation, or non-path identity. It depends on never-type inference, so incomplete semantic information may suppress the assist. Pattern replacement in record fields and or-patterns is subtle because the resulting let pattern must remain syntactically valid.

## Test/Build Signals
Tests cover non-diverging matches, guarded extracting arms, non-identity success expressions, simple option matches, `ref mut` modifiers, nested patterns, break/continue/panic diverging arms, struct field patterns, whole-binding renames, complex tuple patterns, or-pattern parenthesization, and indentation preservation.
