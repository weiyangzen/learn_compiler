# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_let_else_to_match.rs

## Purpose
Implements the `convert_let_else_to_match` assist, which rewrites a Rust `let PAT = EXPR else { ... };` statement into an equivalent `match` expression. When the pattern binds values, the assist produces a `let` initialized from the successful match arm; when it binds no local variables, it replaces the whole statement with a standalone `match`.

## Important APIs/Data Structures
The entry point is `convert_let_else_to_match(acc, ctx) -> Option<()>`. It uses `AssistContext` for token/node lookup and semantic queries, `Assists::add` for registration, and `SyntaxEditor` plus syntax factory helpers for AST construction. The helper `remove_mut_and_collect_idents` recursively rebuilds patterns while collecting `ast::IdentPat` bindings and stripping `mut` from the match pattern where needed. It handles many `ast::Pat` variants, including tuple, tuple-struct, record, slice, range, ref, box, deref, paren, and or patterns.

## Control Flow
The assist triggers at the `else` token or, as a fallback, the `let` token, then casts the enclosing node to `ast::LetStmt`. It rejects let-else statements with explicit type annotations and macro patterns. The else block is normalized either to its tail expression or to a block expression. The initializer and pattern are extracted, identifiers are collected, and semantic resolution filters out constants so constant patterns do not become bindings. The generated match has a successful arm for the transformed pattern and a wildcard arm for the else expression. The replacement is either `match EXPR { ... }` for no bindings or `let binding(s) = match EXPR { ... };` for one or more bindings.

## Dependencies
This handler depends on `syntax` AST nodes, token macros, `RangeItem`, `AstNodeEdit`, and `SyntaxEditor`. It uses rust-analyzer semantics through `ctx.sema.resolve_bind_pat_to_const` to distinguish real bindings from constants in patterns. It depends on assist infrastructure from `crate::{AssistContext, AssistId, Assists}` and on the syntax factory exposed through the editor.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_let_else_to_match")`. Its edits are added for the current VFS file via `builder.add_file_edits(ctx.vfs_file_id(), editor)`. It integrates with the shared assist test harness through `check_assist`, `check_assist_not_applicable`, and `check_assist_target`.

## Risks
Pattern reconstruction is the main risk: every supported pattern kind must preserve source meaning while removing `mut` only from the matching side and reintroducing mutability on the new local binding. Or patterns and repeated bindings can duplicate collected identifiers. Macro patterns are deliberately unsupported. Formatting depends on `indent`, `reset_indent`, and `dedent` behavior, so nested or multiline else bodies are sensitive to syntax factory formatting.

## Test/Build Signals
Inline tests cover rejection of typed let statements, cursor placement inside the else body, macro patterns, target range selection, empty else blocks, indentation, constants, mutable bindings, multiple binders, slices, records, shorthand fields, and nested patterns. Build confidence comes from rust-analyzer assist tests exercising both applicability and exact output.
