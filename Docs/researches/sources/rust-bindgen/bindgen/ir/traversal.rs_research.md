# Research: sources/rust-bindgen/bindgen/ir/traversal.rs

## Purpose

This file defines bindgen's generic graph traversal machinery for IR items. It models references between `ItemId`s as typed edges, provides predicates for deciding which edges are traversable, and implements reusable traversal storage and queue abstractions so callers can perform breadth-first or depth-first walks over the transitive closure of the IR.

The traversal layer is intentionally independent of any one IR item kind. Concrete IR nodes implement `Trace`; traversals implement `Tracer`; `ItemTraversal` ties those together by iteratively resolving each queued item and asking it to emit outgoing edges.

## Important APIs and Data Structures

- `Edge { to: ItemId, kind: EdgeKind }` is the edge payload emitted by `Trace` implementers. It stores the destination item and semantic edge kind.
- `EdgeKind` categorizes IR relationships, including template declarations and arguments, base classes, fields, inner types and vars, methods, constructors, destructors, function returns and parameters, variable types, and type references.
- `TraversalPredicate` is a function pointer type `fn(&BindgenContext, Edge) -> bool` used to filter edges.
- `all_edges`, `only_inner_type_edges`, and `codegen_edges` are the built-in predicates. `codegen_edges` respects `BindgenOptions.codegen_config` and the resolved item's codegen eligibility.
- `TraversalStorage<'ctx>` abstracts seen-set behavior. `ItemSet` is the normal storage; `Paths<'ctx>` records predecessors and detects dangling item IDs.
- `TraversalQueue` abstracts pending-item ordering. `Vec<ItemId>` gives LIFO depth-first behavior; `VecDeque<ItemId>` gives FIFO breadth-first behavior.
- `Tracer` is the sink interface for outgoing edges. Closures `FnMut(ItemId, EdgeKind)` also implement it.
- `Trace` is implemented by IR objects that can enumerate references to other items.
- `ItemTraversal<'ctx, Storage, Queue>` is an iterator over reachable `ItemId`s.
- `AssertNoDanglingItemsTraversal<'ctx>` aliases `ItemTraversal` with path-recording storage and FIFO queue.

## Control Flow

`ItemTraversal::new` initializes storage and queue from root IDs, marking roots as seen with no predecessor. During iteration, `next` pops the next item from the queue, asserts it was already seen and resolves in the context, stores it as `currently_traversing`, and calls `id.trace(ctx, self, &())`.

When an item emits an edge through `visit_kind`, the traversal wraps the destination in `Edge`, runs the predicate, records the edge in storage with the current predecessor, and queues it if this is the first time the destination was discovered.

`Paths::add` has a diagnostic path: every discovered item is mapped to its predecessor, roots map to themselves, and a failed `resolve_item_fallible` triggers a panic containing the path from root to dangling ID.

## Dependencies

The file depends on `BindgenContext` and `ItemId` from `ir::context`, `ItemSet` from `ir::item`, and standard `BTreeMap`/`VecDeque`. It relies on the `Trace` implementation for `ItemId` elsewhere in the IR, and on `BindgenContext::resolve_item`, `resolve_item_fallible`, and `options().codegen_config` for filtering and validation.

## Integration Points

Traversal is the shared infrastructure used by allowlisting, dangling-item assertions, codegen reachability, dependency analysis, and any IR pass that needs to follow item references. `EdgeKind` is the contract between each IR node's `Trace` implementation and higher-level analyses: adding a new semantic relationship elsewhere in bindgen usually requires choosing an existing edge kind or extending this enum and `codegen_edges`.

The `only_inner_type_edges` predicate supports no-recursive-allowlist mode while preserving anonymous or nested type dependencies. `codegen_edges` integrates with `CodegenConfig` so disabled categories such as vars, methods, or destructors do not keep unrelated items live.

## Risks

- Misclassified `EdgeKind`s can cause allowlisting or codegen pruning to include too much or drop required dependencies.
- `codegen_edges` uses static assumptions for non-generic edge targets. If a new edge kind points to a different item class than expected, filtering can become unsound.
- `ItemTraversal::new` does not validate root IDs immediately with normal storage; invalid roots are caught later by iterator assertions or `Paths`.
- `Paths::add` panics on dangling IDs by design. That is useful for debug assertions but unsuitable for recoverable user-facing diagnostics.
- Queue choice changes traversal order, which can affect diagnostics or deterministic behavior in callers that observe iteration order.

## Test and Build Signals

No unit tests live in this file. Build-time coverage comes from Rust type checking of every `Trace`/`Tracer` integration and from downstream tests that exercise allowlisting, codegen configuration, template traversal, and dangling-item assertions. Useful targeted signals would include bindgen tests for no-recursive allowlists, codegen disabled categories, template instantiations, and intentionally broken IR references in debug-only assertion paths.
