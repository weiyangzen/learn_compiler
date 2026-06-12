# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_explicit_type.rs

## Purpose
This handler inserts or replaces an explicit type annotation for let bindings and closure parameters using semantic type inference. It also supports replacing `_` placeholder types.

## Important APIs/Data Structures
`add_explicit_type` is the handler. It works over `Either<LetStmt, Param>`, uses `walk_ty` to detect infer placeholders, and uses HIR `HirDisplay` via `display_source_code` to produce a source-level type string.

## Control Flow
For let statements, the cursor must be before the `=` token. For params, the parameter must belong to a closure, not a normal function. If an existing ascribed type exists and contains no `_`, the assist is rejected. It infers the type from an initializer for simple ident patterns or from the pattern otherwise, adjusts it, rejects unresolved non-parameterized unknowns and closures, renders the type in the current module, then inserts `: Ty` after the pattern or replaces the existing type.

## Dependencies
The handler depends on `either`, HIR type display, `ide_db::syntax_helpers::node_ext::walk_ty`, syntax AST nodes, and local assist APIs.

## Integration Points
The assist registers `AssistId::refactor_rewrite("add_explicit_type")`. It uses `ctx.sema.scope`, `type_of_expr`, and `type_of_pat`, so it integrates with HIR inference and path rendering.

## Risks
Type rendering can fail for unnameable or unresolved types. Closure types are rejected because they cannot be named directly. Cursor-position rules avoid rewriting after the initializer but can surprise users selecting larger ranges. Partially unknown generic types may still render if there are type arguments.

## Test/Build Signals
The local tests use `check_assist`, `check_assist_not_applicable`, and `check_assist_target`. They cover simple lets, `_` replacement, patterns, closure parameters, defaulted generics, unresolved `None`, closure values, already typed bindings, function params, and target range behavior.
