# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/tree_visitor.rs

## Purpose
This file implements controlled traversal over Tree Borrows trees. Its main job is to visit the accessed node, ancestors, descendants, and foreign subtrees in an order that preserves useful diagnostics while allowing callers to mutate per-node permission state.

## Important APIs/data structures
`NodeAppArgs` bundles the current `UniIndex`, `AccessRelatedness`, mutable `UniValMap<Node>`, and caller-provided mutable data. `TreeVisitor` exposes mutable nodes plus traversal state. `ContinueTraversal` lets a caller recurse into or skip a foreign subtree. `ChildrenVisitMode` selects whether children of the accessed node are included. Internally, `TreeVisitorStack` stores `(UniIndex, AccessRelatedness, RecursionState)` entries to emulate recursive bottom-up traversal without borrowing conflicts.

## Control flow
`go_upwards_from_accessed` first applies the propagation callback to the accessed node, optionally pushes its children as foreign accesses, then walks ancestors as local accesses while pushing sibling subtrees for later processing. It reverses the stack so later processing follows diagnostic order. `finish_foreign_accesses` walks the stack bottom-up: it calls `f_continue` before descending into foreign subtrees and calls `f_propagate` after children. Public methods compose those pieces for full access traversal, non-children traversal, or subtree-only traversal.

## Dependencies
The file depends on `tree::{AccessRelatedness, Node}` and the `unimap` index/value map types. It is generic over the caller's data and error type, which keeps it independent of concrete Tree Borrows permission logic.

## Integration points
Tree access handling uses this visitor to apply permission transitions while preserving a stable error order: local permission failures near the accessed node first, then protector violations from children and foreign subtrees. Traversal also underpins optimizations that skip subtrees with no relevant state.

## Risks
The code assumes callers do not mutate parent or child links during traversal; doing so would invalidate the stack and can corrupt traversal. The order is part of diagnostics and optimization behavior, so seemingly harmless traversal changes can alter reported errors or skip opportunities. The callback gets mutable access to all nodes, so invariants are enforced by convention rather than type-level restrictions.

## Test/build signals
Build signals are normal Rust type checking plus Tree Borrows tests that depend on stable traversal behavior. Regression tests should cover accessed-node children inclusion, skipped subtree behavior, and diagnostics order for permission and protector failures.
