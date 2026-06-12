# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/bind_unused_param.rs

## Purpose
This handler offers a quick fix for unused function parameters by inserting `let _ = name;` at the start of the function body. It intentionally binds only non-underscore identifier parameters that semantic usage search reports as unused.

## Important APIs/Data Structures
- `bind_unused_param(acc, ctx)` is the only handler function.
- It inspects `ast::Param`, `ast::Pat::IdentPat`, `ast::Fn`, and the function `stmt_list`.
- It converts the parameter to `Definition::Local` and queries `usages(&ctx.sema).at_least_one()`.
- `line_index(ctx.db(), ctx.vfs_file_id())` determines whether the body is single-line for formatting.

## Control Flow
The assist finds a parameter at the cursor, requires an identifier pattern whose name does not start with `_`, resolves it to a local definition, and exits if any usage already exists. It then finds the enclosing function and body braces. The registered quick fix inserts a newline plus one indentation level and `let _ = name;` immediately after `{`; if `{}` is on one line, it also inserts a trailing newline and original indentation before `}`.

## Dependencies
The file depends on assist context types, `ide_db::defs::Definition`, line-index utilities, and syntax AST edit helpers for indentation.

## Integration Points
The assist is a `quick_fix("bind_unused_param")`, so it is likely surfaced from unused-parameter diagnostics. It edits only the current file and uses semantic usage search to avoid offering the fix for already-used parameters.

## Risks
The ancestor walk assumes the parameter is directly under a function-like node where `ancestors().nth(2)` is the `ast::Fn`; unusual syntax or future AST changes could break that assumption. The fix is not offered for destructuring parameters or underscore-prefixed names. Formatting is simple and may not handle all style preferences, but it preserves basic indentation and single-line bodies.

## Test/Build Signals
Tests cover normal and `ref` parameters, generic and trait method contexts, single-line bodies, and non-applicability for used parameters, already-underscore names, and unrelated local variables. Coverage markers check the single-line insertion and "keep used" paths.
