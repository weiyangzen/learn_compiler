# Research: sources/rust/compiler/rustc_ast/src/visit.rs

## Purpose
This file defines AST traversal infrastructure for immutable visitors and shared visitor helpers. It provides visitor result abstraction, visitable/walkable traits, generated visitor methods, default tree-walking behavior, and context enums for function, lifetime, bound, and associated-item traversal.

## Important APIs/Data Structures
- Re-exports `VisitorResult`, `try_visit`, `visit_opt`, `walk_list`, and `walk_visitable_list` from `rustc_ast_ir`.
- `AssocCtxt`, `FnCtxt`, `BoundKind`, and `LifetimeCtxt` annotate traversal context.
- `Visitable<'a, V>` and `Walkable<'a, V>` model node-specific entry and default recursive walking.
- `FnKind` abstracts item, method, foreign, closure, and delegation-like function shapes inside generated visitor code.
- The generated `Visitor<'ast>` trait contains default `visit_*` methods for most AST node types and calls matching `walk_*` functions.
- `walk_item`, `walk_assoc_item`, `walk_fn`, `walk_stmt`, and many generated `walk_*` functions implement recursive traversal.

## Control Flow
Macro definitions build repetitive visitor boilerplate. A `visit_*` method typically receives a node, then by default calls the corresponding `walk_*` function. Walk functions visit fields in AST order and use `try_visit!` so visitors can either be infallible `()` visitors or short-circuiting `ControlFlow`/`Result` visitors. Blanket `Visitable` impls handle boxes, options, slices, vectors, tuples, and spanned values.

## Dependencies
The module depends heavily on `crate::ast` node definitions, `node_id`, `token`, spans, mut-visitor result traits for shared macro generation, `smallvec` for mut-visitor-compatible method signatures, and `rustc_ast_ir::visit` for generic visitor result handling.

## Integration Points
Compiler analyses and transformations that need read-only AST traversal implement `Visitor`. Lowering helpers, validation passes, lint-like logic, and diagnostics can override narrow `visit_*` methods while relying on default walking for the rest of the tree. `delegation.rs` uses this visitor infrastructure for `SelfResolver`.

## Risks
Generated visitor order is a public expectation for compiler passes. New AST fields or variants must be wired into the appropriate `walk_*` path, or visitors silently miss syntax. Context enums must be propagated accurately because many passes distinguish lifetimes, bounds, and associated-item positions. Short-circuiting support depends on every recursive call using `try_visit!`.

## Test/Build Signals
There are no direct tests in the file. The build will catch many missing AST variant matches, but missed traversal fields can compile successfully and require pass-specific tests. Any visitor changes should be validated through AST traversal users, lowering, lint, and parser UI coverage.
