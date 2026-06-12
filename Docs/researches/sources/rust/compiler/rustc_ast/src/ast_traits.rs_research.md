# Research: sources/rust/compiler/rustc_ast/src/ast_traits.rs

## Purpose

`ast_traits.rs` defines small capability traits over selected AST node types. These traits let macro expansion and token/attribute collection code treat heterogeneous AST fragments uniformly when they need node IDs, collected tokens, or attributes.

## Important APIs and Data Structures

- `HasNodeId` exposes `node_id()` and `node_id_mut()` for AST nodes with a `NodeId`.
- `HasTokens` exposes optional `LazyAttrTokenStream` access and mutation.
- `HasAttrs` exposes `attrs()`, `visit_attrs()`, and the `SUPPORTS_CUSTOM_INNER_ATTRS` constant.
- `AstNodeWrapper<Wrapped, Tag>` is a transparent wrapper used to add tag-specific typing while forwarding supported AST traits.
- Macro families `impl_has_node_id`, `impl_has_tokens`, `impl_has_tokens_none`, `impl_has_attrs`, and `impl_has_attrs_none` provide the concrete implementations.

## Control Flow

The file is mostly trait implementation glue. Concrete AST types are grouped by whether they own an `id`, a `tokens` field, or an `attrs` field. `Option<T>` and `Box<T>` forward capability methods to the contained node. `StmtKind` dispatches token and attribute access to the active statement variant, and `Stmt` forwards to `StmtKind`. `Attribute` token access only works for normal attributes and panics for doc-comment attributes because doc comments are represented compactly rather than as full token streams.

## Dependencies

The module imports core AST types from `crate`, `LazyAttrTokenStream` from `crate::tokenstream`, `AttrKind` and `AttrVec` for attribute storage, and `NodeId` for identity. It uses `PhantomData` for `AstNodeWrapper` tagging and `fmt::Debug` for wrapper diagnostics.

## Integration Points

Macro expansion, token collection, and AST fragment handling can use these traits instead of matching every node type manually. The `SUPPORTS_CUSTOM_INNER_ATTRS` flag is an optimization and correctness signal for code that decides whether inner custom attributes may appear. `AstNodeWrapper::from_mut` provides a transparent cast for temporary tagged views while retaining access to the wrapped node's trait implementations.

## Risks

The trait implementations are intentionally not exhaustive; adding new AST node kinds or fields does not automatically make them visible to these capability layers. Misclassifying `SUPPORTS_CUSTOM_INNER_ATTRS` can cause token collection to skip relevant inner attributes or do unnecessary work. `Attribute` token access panics on doc comments, so callers must know whether an attribute has normal token storage before using `HasTokens`.

## Test and Build Signals

Compilation verifies trait coverage for listed node types and wrapper forwarding. Behavior is indirectly tested through macro expansion, attribute collection, proc-macro token preservation, and parser tests involving statement-level attributes. Changes should be checked with tests that collect tokens for items, statements, expressions, normal attributes, and doc comments.
