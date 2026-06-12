# Research: sources/rust/compiler/rustc_trait_selection/src/traits/specialize/specialization_graph.rs

## Purpose

`specialization_graph.rs` implements insertion and lookup helpers for the trait impl specialization graph. It arranges impls under their trait or parent impl according to specialization relationships, detects non-specializing overlap, records remote graph edges from crate metadata, and locates the associated item definition that is active for a given impl.

## Important APIs and Data Structures

- The file re-exports graph types from `rustc_middle::traits::specialization_graph`, including `Graph`, `Children`, `Node`, `LeafDef`, and overlap mode types.
- `FutureCompatOverlapErrorKind` and `FutureCompatOverlapError` represent overlap that is currently linted rather than hard errored.
- Internal `Inserted` records whether insertion became a sibling, should replace children, or should recurse into an existing child.
- `ChildrenExt::insert_blindly()`, `remove_existing()`, and `insert()` manipulate one sibling set.
- `GraphExt::insert()` inserts a local impl into the full graph and returns overlap or future-compat information.
- `GraphExt::record_impl_from_cstore()` records parent-child edges loaded from crate metadata.
- `assoc_def()` finds the leaf associated item definition in the specialization hierarchy.

## Control Flow

Child insertion filters possible siblings by simplified self type when possible, always considering blanket impls. For each possible sibling it calls coherence overlap checking with leak-check skipping, ignores explicitly permitted overlap, and asks `tcx.specializes()` in both directions. If the new impl specializes the sibling, insertion recurses under that sibling. If the sibling specializes the new impl, the sibling is queued to become a child. If overlap exists but neither specializes the other, insertion returns an `OverlapError` or records a future-compat leak-check lint.

Graph insertion starts at the trait root, computes a simplified self type, and repeatedly inserts into the current parent's children. A new sibling is inserted directly. Replacement rewires parent and child maps so the new impl sits between the old parent and the replaced children. Recursion descends until a position is found. Erroneous trait refs are inserted blindly at the root to avoid cascading diagnostics.

`assoc_def()` first checks the concrete impl for an implementor item to avoid recursion while the graph is being built. If absent, it walks trait ancestors from the specialization graph and returns the leaf definition, ensuring local impl parameters are constrained before projection can use them.

## Dependencies

The file depends on fast-reject simplified self types from `rustc_middle::ty::fast_reject`, graph storage from `rustc_middle`, overlap and specialization checks from sibling `specialize/mod.rs` and `crate::traits::coherence`, `TyCtxt` impl metadata queries, and associated-item metadata such as `impl_item_implementor_ids()`, `associated_item()`, `trait_def().ancestors()`, and `enforce_impl_non_lifetime_params_are_constrained()`.

## Integration Points

`specialize/mod.rs` calls `GraphExt::insert()` from the specialization graph query provider and reports returned errors. Remote crates provide cached parent data through `record_impl_from_cstore()`. Trait selection winnowing indirectly relies on the same `tcx.specializes()` relation used here. Associated type projection and default item lookup call `assoc_def()` to resolve which impl or trait item is active at a specialization leaf.

## Risks

Graph rewiring must keep `parent` and `children` maps consistent; a missed removal or insertion can make ancestor walks wrong or cyclic. Fast-reject filtering must never skip a possible overlapping sibling. Leak-check future-compat handling runs overlap twice with different leak-check modes, so changing that flow can turn lints into errors or hide real conflicts. `assoc_def()` is query-cycle sensitive and has a manual fast path for direct impl items; removing it can cause infinite recursion while building graphs. Constraint enforcement prevents unconstrained impl parameters from leaking into projection results.

## Test and Build Signals

Signals include specialization graph query tests, associated type default/specialization tests, overlap and permitted-overlap tests, cross-crate specialization metadata tests, and leak-check future-compat lint tests. Failures often appear as wrong associated item chosen, E0119 changes, query-cycle ICEs, graph-parent assertion bugs, or projection ICEs involving unconstrained parameters.
