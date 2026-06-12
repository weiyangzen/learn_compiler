# Research: sources/rust/compiler/rustc_resolve/src/def_collector.rs

## Purpose

`def_collector.rs` walks AST fragments to assign `LocalDefId`s and owner tables before or during reduced-graph construction. It tracks macro invocation parents, owner transitions, impl-trait context, const-argument context, field indices, and expansion placeholders so later resolver and lowering phases have stable definition identities.

## Important APIs and Data Structures

- `collect_definitions()` is the entry point for an `AstFragment` and returns the updated `macro_rules` scope.
- `DefCollector` stores a mutable `Resolver`, current `InvocationParent`, and current `ParentScope`.
- `create_def()` creates non-owner definitions under the current invocation parent.
- `with_owner()` creates a new owner definition and `PerOwnerResolverData` table.
- Context helpers `with_parent()`, `with_impl_trait()`, and `with_const_arg()` temporarily update collection state.
- `collect_field()` handles named, tuple, and placeholder fields.
- `visit_macro_invoc()` records expansion IDs to invocation parents.
- The `visit::Visitor` implementation handles items, functions, foreign items, variants, generics, associated items, patterns, anon consts, expressions, types, statements, crate roots, attributes, and inline asm.

## Control Flow

`collect_definitions()` enters the invocation owner's table and visits the supplied fragment. Each AST construct that owns or defines a compiler item calls `create_def()` or `with_owner()`, then delegates to reduced-graph visitor methods from `build_reduced_graph.rs` where appropriate. Macro placeholders record their invocation parent and scope instead of creating normal definitions. Async functions and async closures synthesize opaque return and closure definitions to match desugared HIR ownership. Impl Trait creates either universal type parameters or existential opaque types depending on the current context.

Const arguments and inline consts are classified differently under `min_generic_const_args`, using `ConstArgContext` to decide whether a `const {}` block becomes an anon const or inline const. Attributes update builtin-attribute tracking and mark traversal as inside an attribute.

## Dependencies

The file depends on `rustc_ast` visitor/types, attribute parsing, expansion `AstFragment`, HIR `DefKind` and namespaces, `TyCtxtFeed`, `PerOwnerResolverData`, spans/symbols, resolver context types, macro scope references, and reduced-graph methods implemented in `build_reduced_graph.rs`.

## Integration Points

Macro expansion calls `collect_definitions()` for new fragments. `build_reduced_graph.rs` extends `DefCollector` with graph-building methods used throughout this visitor. Later compiler phases rely on the owner tables, node-to-def mappings, macro invocation parent maps, field names/indices, builtin attribute records, and impl-trait/anon-const definition layout produced here.

## Risks

Definition parentage must mirror later HIR lowering and desugaring, especially for async functions, closures, impl Trait, anon consts, inline consts, and inline asm operands. Placeholder handling must preserve macro expansion context without duplicating definitions. Owner table replacement/restoration is stateful and must be balanced. Feature-gated `min_generic_const_args` paths can affect stable definition identities.

## Test and Build Signals

Signals include resolver/lowering tests for stable `DefId` assignment, macro expansion placeholders, async fn and async closure ownership, impl Trait in argument/return/binding positions, const generic argument handling, inline consts, inline asm const operands, and bootstrap assertions around owner tables and placeholder indices.
