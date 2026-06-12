# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unwrap_return_type.rs

## Purpose

This handler provides two rewrite assists for functions and block-bodied closures whose explicit return type is `Option<T>` or `Result<T, E>`. It rewrites the return type to the wrapped success type and removes corresponding `Some(...)`, `Ok(...)`, `Err(...)`, or `None` wrappers from tail positions so the body shape matches the unwrapped return type.

## Important APIs/Data Structures

- `unwrap_return_type(acc, ctx)` is the assist entry point registered by `lib.rs`.
- `UnwrapperKind` models the supported wrappers: `Option` and `Result`. It supplies assist IDs, labels, and the famous core enum used for semantic matching.
- `FamousDefs` resolves `core::option::Option` and `core::result::Result` in the current crate context.
- `extract_wrapped_type` parses the first generic type argument from a path type, producing `T` from `Option<T>` or `Result<T, E>`.
- `tail_cb_impl`, `walk_expr`, and `for_each_tail_expr` collect expressions that can determine the function or closure return value, including explicit `return` expressions and nested `break` tail expressions.
- `SyntaxFactory` through `editor.make()` builds replacement expressions such as unit `()` or bare `return`.

## Control Flow

The assist first finds an `ast::RetType` at the cursor and checks whether its parent is an `ast::Fn` or a block-bodied `ast::ClosureExpr`. It resolves the syntactic return type semantically and only continues when it is an enum matching the core `Option` or `Result` enum for one of the `UnwrapperKind` values.

After extracting the first generic argument, the edit closure gathers all tail expressions from explicit returns and the outer body expression. The return type is replaced by the extracted type, or removed entirely when the extracted type is unit. Then each collected tail expression is inspected: calls to `Some` are replaced by their argument for `Option`, calls to `Ok` or `Err` are replaced by their argument for `Result`, and `None` is rewritten to `()` for `Option`. Unit-return rewrites delete wrappers more aggressively, replacing `return Some(())`-like forms with bare `return` or rebuilding statement lists.

Snippet support is used for `None -> ()`: the new unit expression receives a placeholder, and the final rewritten unit expression gets a tabstop-after annotation.

## Dependencies

This file depends on `syntax` AST node types, token kinds, `match_ast!`, `NodeOrToken`, and AST editing support exposed through the assist editor. It depends on `ide_db::syntax_helpers::node_ext` to discover tail expressions and on `ide_db::famous_defs::FamousDefs` for standard-library type identity. It also uses `hir` semantic types and enums through `ctx.sema`.

## Integration Points

The handler is exported inside the private `handlers` module by `lib.rs` and appears in the global handler list as `unwrap_return_type::unwrap_return_type`. Its doc comments generate doctests in `tests/generated.rs` for `unwrap_option_return_type` and `unwrap_result_return_type`. Its behavior is exercised through the shared test harness in `tests.rs`, especially the `check_doc_test` path for generated assist documentation.

## Risks

Wrapper detection combines semantic type resolution with syntactic generic extraction. This means the assist can identify aliases or qualified core wrapper types semantically, but still needs a syntactic `PathType` with generic arguments to extract the replacement type. Wrapper expression detection is string-based for paths such as `Some`, `Ok`, `Err`, and `None`; qualified or shadowed constructors may not be rewritten correctly. Rewriting `Err` to its payload when unwrapping `Result<T, E>` can intentionally produce code that no longer type-checks if error and success payloads differ. Unit-return cleanup is structurally delicate because it edits surrounding return expressions and statement lists, so formatting and empty-block behavior are important regression points.

## Test/Build Signals

The generated doctests cover the basic `Option<i32>` and `Result<i32>` return-type unwrap examples. Meaningful validation signals are `cargo test -p ide-assists unwrap_option_return_type`, `cargo test -p ide-assists unwrap_result_return_type`, or the broader generated assist doctest suite. Tests should also cover block-bodied closures, `None` conversion, explicit `return`, tail expressions inside `break`, unit return extraction, already-unwrapped types, and cases where the cursor is outside `ast::RetType`.
