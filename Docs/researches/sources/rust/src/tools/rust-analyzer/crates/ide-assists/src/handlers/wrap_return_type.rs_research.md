# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/wrap_return_type.rs

## Purpose

This handler provides grouped assists that wrap an explicit function or block-bodied closure return type in `Option` or `Result`. It also wraps tail return expressions in `Some(...)` or `Ok(...)` so the body continues to match the new return type.

## Important APIs/Data Structures

- `wrap_return_type(acc, ctx)` is the assist entry point.
- `WrapperKind` models `Option` and `Result`, including assist IDs, labels, constructor names, core enum lookup, and symbols used for alias search.
- `FamousDefs` locates the core `Option` and `Result` enum definitions for semantic identity checks.
- `wrapper_alias` searches the current scope for a type alias named `Option` or `Result` that resolves to the corresponding core enum and synthesizes generic arguments for that alias.
- `tail_cb_impl`, `walk_expr`, and `for_each_tail_expr` collect tail expressions from explicit returns, body tails, and break expressions.
- `SyntaxFactory` builds `Option<T>`, `Result<T, _>`, alias path types, constructor calls, inferred type arguments, and snippet placeholders.

## Control Flow

The handler first finds an `ast::RetType` and requires its parent to be a function or block-bodied closure. It resolves the current return type semantically and creates a `FamousDefs` view for the current crate. For each `WrapperKind`, it skips the assist when the current return type is already the corresponding core enum. Otherwise, it registers a grouped assist under `Wrap return type in...`.

Inside the edit closure, it chooses the new return type. If a local wrapper alias shadows the default wrapper name and resolves to the same core enum, `wrapper_alias` constructs an alias path and semantic wrapper type. Otherwise, the edit uses `Option<T>` or `Result<T, _>`. The code then collects all tail expressions and checks each expression's inferred type against the semantic new return type. Expressions already compatible with the wrapped type are left unchanged; other tail expressions are replaced with `Some(expr)` or `Ok(expr)`. Finally, the return type syntax is replaced. For `Result`, the first generic argument that is not the old return type receives a snippet placeholder, usually the error type.

## Dependencies

This file depends heavily on semantic infrastructure: `hir::HasSource`, semantic type resolution, alias resolution through `resolve_mod_path`, and `could_unify_with`. It also depends on `ide_db::famous_defs`, grouped assist labels from `ide_db::assists::GroupLabel`, and syntax traversal helpers for tail expression discovery. AST construction and edits come through `syntax_factory::SyntaxFactory` and the assist editor.

## Integration Points

The handler is included in `lib.rs` as `wrap_return_type::wrap_return_type`. Its doc comments produce generated doctests for `wrap_return_type_in_option` and `wrap_return_type_in_result` in `tests/generated.rs`. Its in-file tests use `check_assist_by_label` and `check_assist_not_applicable_by_label` from `tests.rs` because the handler registers multiple grouped assists.

## Risks

The assist relies on type inference to avoid double-wrapping expressions already compatible with the new wrapper type. In incomplete or invalid code, inferred types may be missing and expressions may be wrapped anyway. The alias path is useful but complex: it assumes the first type parameter is the old return type, fills lifetimes with `'_`, and fills other generics with `_`, which may not match every alias design. Tail-expression traversal must stay aligned with Rust expression semantics, especially around `return`, `break`, blocks, and closures. The `Result` placeholder selection is syntactic and may pick a non-error argument when an alias changes generic ordering.

## Test/Build Signals

Tests in the file cover simple function and closure returns, cursor placement, non-block closures, already wrapped return types, tail expressions, and break/tail splitting. Generated doctests validate the public documentation examples. Useful validation commands are `cargo test -p ide-assists wrap_return_type`, `cargo test -p ide-assists doctest_wrap_return_type_in_option`, and `cargo test -p ide-assists doctest_wrap_return_type_in_result`. High-risk areas for extra testing include local type aliases, already-wrapped tail expressions, nested control-flow tails, and snippet behavior with and without snippet capability.
