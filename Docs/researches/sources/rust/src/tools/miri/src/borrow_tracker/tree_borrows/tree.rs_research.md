# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/tree.rs

## Purpose

`tree.rs` owns the core Tree Borrows allocation data structure and traversal logic. It tracks parent/child relationships between tags, per-location permissions, wildcard access caches, retag insertion, memory access propagation, deallocation checks, protector-release effects, and provenance-GC compaction.

## Important APIs/data structures

- `LocationState` stores whether a location has been accessed, its `Permission`, and its idempotent foreign-access summary.
- `LocationTree` stores per-node `LocationState`s for one allocation range plus an `ExposedCache`.
- `Tree` stores `tag_mapping`, `nodes`, range-based `locations`, and ordered `roots` including wildcard subtree roots.
- `Node` stores tag, parent, children, default initial permission/SIFA, exposure flag, and `NodeDebugInfo`.
- `Tree::new()` creates the root node and initializes in-bounds root bytes to accessed `Unique`.
- `Tree::new_child()` inserts a retagged pointer node and writes its initial states into affected ranges.
- `Tree::perform_access()`, `dealloc()`, and `perform_protector_end_access()` are the main allocation operations.
- `LocationTree::perform_access()`, `perform_normal_access()`, and `perform_wildcard_access()` perform per-range traversal and updates.
- `Tree::remove_unreachable_tags()` and helpers support provenance GC.
- `VisitProvenance` keeps roots and exposed tags alive.

## Control flow

Normal access identifies the source tag, iterates over affected range-map segments, and asks `LocationTree` to traverse the tree. The source tree is handled precisely with `TreeVisitor`, which visits the accessed node, parents, children, and other nodes with computed `AccessRelatedness`. Other roots are handled as wildcard-style accesses using `ExposedCache` to infer whether each node may see a local, foreign, either, or invalid access.

On each visited node, missing location state is lazily initialized from the node default, SIFA optimization may skip known-no-op foreign subtrees, `LocationState::perform_transition` updates permissions, records history events, and updates wildcard exposure cache when an exposed node's allowed access level changes. Retag insertion creates a new node, stores inside-range states, leaves outside locations lazy through defaults, and weakens ancestor SIFA summaries if the new child would violate the parent/child invariant.

Deallocation first performs a write access, then scans affected locations for strongly protected accessed non-`Cell` tags. Protector release emits a special function-exit access only on locations accessed by the protected tag and skips children of the protected tag. GC removes unreachable leaves and safely replaces some dead single-child parents only when permission replacement is proven conservative.

## Dependencies

The file depends on diagnostics types, permission transitions, idempotent foreign-access summaries, `TreeVisitor`, `UniKeyMap`/`UniValMap`, `ExposedCache`, Miri allocation/range/provenance types, `GlobalState`, `ProtectorKind`, `SmallVec`, and `DedupRangeMap`.

## Integration points

`mod.rs` calls this file for all Tree Borrows memory hooks and retag insertion. `diagnostics.rs` consumes `Tree`, `LocationState`, and node debug information for printing and errors. `perms.rs` provides the black-box permission transitions and GC replacement predicate. `wildcard` and `tree_visitor` are central collaborators for approximate provenance and traversal order.

## Risks

Lazy per-location initialization must remain consistent with node defaults and range splitting. Wildcard subtrees approximate unknown parentage; incorrect exposure-cache updates can either miss UB or reject valid accesses. Traversal order matters, especially for wildcard access precision and protector diagnostics. SIFA skipping must be conservative, and GC compaction must not remove a parent whose permission would still block a child access.

## Test/build signals

Signals include Tree Borrows access propagation tests, wildcard provenance and exposed-tag tests, protector-release and deallocation tests, provenance-GC tests including tree compaction, diagnostics tests that depend on traversal order, builds with `expensive-consistency-checks`, and broad Miri Tree Borrows pass/fail suites.
