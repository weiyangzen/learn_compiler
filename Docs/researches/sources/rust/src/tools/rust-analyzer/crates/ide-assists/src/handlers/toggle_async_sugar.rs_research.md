# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/toggle_async_sugar.rs

## Purpose
This handler toggles function signatures between `fn -> impl Future<Output = T>` and `async fn -> T`. It provides `sugar_impl_future_into_async` and `desugar_async_into_impl_future`, intentionally leaving the function body unchanged.

## Important APIs/Data Structures
Entry points are `sugar_impl_future_into_async(acc, ctx)` and `desugar_async_into_impl_future(acc, ctx)`. Helpers are `unwrap_future_output` and `following_whitespace`. It uses `ast::Fn`, `ast::RetType`, `ast::ImplTraitType`, `ast::Path`, `FamousDefs`, `ModuleDef`, `HasGenericArgs`, `HasVisibility`, `TextRange`, and syntax tokens.

## Control Flow
The sugar assist finds a return type at the cursor, verifies the function is neither already `async` nor `const`, and requires the return type to be `impl Trait` whose first path bound resolves to core `Future`. It extracts the associated `Output` type. If the output is `()`, it deletes the whole return type plus nearby whitespace; otherwise it replaces the `impl Future<Output = T>` type with `T`. It inserts `async` after visibility or before `fn`.

The desugar assist finds the `async` keyword, locates the function and parameter-list close paren, computes the return type or defaults to `()`, finds a path to core `Future` from the current module, deletes `async` plus following whitespace, and either replaces the return type with `impl Future<Output = T>` or inserts a new return type.

## Dependencies
The handler depends on famous definitions to identify `core::future::Future`, HIR module path finding to render the future trait path, edition-aware display, and syntax-range editing for whitespace-sensitive signature rewrites.

## Integration Points
The assists register with IDs `sugar_impl_future_into_async` and `desugar_async_into_impl_future`. They integrate with import/path configuration, so desugaring may produce `Future`, `future::Future`, or `core::future::Future` depending on scope.

## Risks
Only the signature changes; bodies such as `async { ... }` are not simplified, and plain bodies are not wrapped in `async { ... }`. The sugar path only inspects the first path type bound and needs an `Output = ...` associated type argument. Whitespace deletion around `async` and unit returns is delicate, especially with visibility and modifiers.

## Test/Build Signals
Tests cover sugaring/desugaring with and without `use`, unit and non-unit outputs, nested futures, not-applicable cases, function declarations, extra trait bounds, tuple output types, modifiers such as visibility/unsafe/extern/generics/where clauses, and functions with bodies.
