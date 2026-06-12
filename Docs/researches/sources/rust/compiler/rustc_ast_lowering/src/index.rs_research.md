# Research: sources/rust/compiler/rustc_ast_lowering/src/index.rs

## Purpose

This file builds the owner-local HIR node index for one HIR owner. It walks an `OwnerNode`, records each encountered HIR node in an `IndexVec<ItemLocalId, ParentedNode>`, and records parent relationships for nested owner items. The resulting map is used by HIR queries to resolve `HirId` values to nodes and parent information.

## Important APIs/data structures

- `index_hir` is the public entry point for indexing a HIR owner.
- `NodeCollector<'a, 'hir>` is the visitor state object.
- `nodes: IndexVec<ItemLocalId, ParentedNode<'hir>>` stores owner-local HIR nodes.
- `parenting: LocalDefIdMap<ItemLocalId>` stores the parent local id for nested owner definitions encountered below the current owner.
- `parent_node: ItemLocalId` tracks the current parent while visiting children.
- `bodies: SortedMap<ItemLocalId, &'hir Body<'hir>>` supplies body data for `visit_nested_body`.
- `insert`, `with_parent`, and `insert_nested` are the core helper methods.

## Control flow

`index_hir` initializes the node vector with `Node::Err` placeholders and installs the owner node at `ItemLocalId::ZERO` with an invalid parent. It creates a `NodeCollector` and dispatches to the appropriate visitor method based on the owner kind: crate module, item, trait item, impl item, or foreign item.

After traversal, `index_hir` scans for remaining `Node::Err` placeholders. Any unvisited local id triggers a delayed bug with the missing `HirId`, catching lowering or visitor coverage mistakes.

`NodeCollector::insert` validates that the inserted HIR id belongs to the current owner, is not the owner root, and is not the current parent. In debug builds it also checks owner consistency and incremental-compilation span parents. It then writes a `ParentedNode` using the current parent id.

Most visitor methods insert the node, call `with_parent` to make that node the parent, and delegate to `intravisit::walk_*`. Nested item references do not descend into the nested owner; instead `insert_nested` records the relationship from nested `LocalDefId` to current parent local id. Bodies are looked up in the supplied `bodies` map and then visited.

Special cases include inserting constructors for tuple/unit structs and enum variants, representing inference nodes as type/const/ambiguous nodes based on `InferKind`, and skipping insertion for lifetime precise-capturing args because intravisit reaches them as `Node::Lifetime`.

## Dependencies

The file depends on HIR definitions and intravisit from `rustc_hir`, `LocalDefIdMap` from HIR def ids, `SortedMap`, `IndexVec`, `TyCtxt`, span utilities, `span_bug`, and tracing instrumentation. It does not lower AST itself; it indexes already-lowered HIR.

## Integration points

`index_hir` is part of the HIR map construction pipeline after AST lowering has produced owner nodes and bodies. Its output connects HIR ids to node data for later compiler queries. It also establishes nested-owner parent relationships needed when querying parent item context without deeply merging nested owner nodes into the current owner map.

The visitor must stay aligned with HIR node variants and `intravisit` traversal behavior. Any new HIR node with a `HirId` generally needs a corresponding visitor insertion here.

## Risks

- Missing a visitor insertion leaves a `Node::Err` placeholder and emits a delayed bug after traversal.
- Inserting with the wrong parent corrupts parent queries and can affect diagnostics, linting, and analysis.
- HIR ids must belong to the current owner; cross-owner ids trigger debug span bugs.
- Constructor HIR ids for tuple/unit structs and variants are not found by generic walking unless manually inserted.
- `visit_path_segment` currently notes a FIXME because it does not set the path segment as parent while walking its children.
- Span parent checks under incremental compilation are debug-only but catch important source-map invariants.

## Test/build signals

Relevant signals are full compiler builds, HIR map/query tests, incremental compilation debug assertions, and tests that exercise newer HIR nodes such as const args, precise captures, pattern type patterns, inline consts, opaque types, and constructors. Any delayed bug stating an ID was not encountered when visiting item HIR points directly to indexing coverage problems.
