# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/diagnostics.rs

## Purpose

`diagnostics.rs` turns Tree Borrows state transitions into readable diagnostics, history entries, debug names, and tree-printing output. It does not implement the permission model itself; it explains why an access failed and shows relevant tag history and allocation state.

## Important APIs/data structures

- `AccessCause` distinguishes explicit accesses, reborrow-implied accesses, deallocation, and function-exit protector release.
- `Event` records a permission transition, access cause, relatedness, access range, internal transition range, and source span.
- `DiagnosticInfo` packages current access metadata and creates `Event`s.
- `History` and `HistoryData` store and format per-tag creation and transition history.
- `NodeDebugInfo` stores a tag, optional human-readable names, and history.
- `TransitionError` classifies child-access denial, protected disablement, and protected deallocation.
- `TbError::build()` creates `TerminationInfo::TreeBorrowsUb` machine-stop errors.
- `no_valid_exposed_references_error()` reports failed wildcard accesses.
- Display helper structs and `Tree::print_tree()` format borrow trees and permissions.

## Control flow

Tree and permission code create `DiagnosticInfo` for each affected range. When a transition changes a permission, the node history records an `Event`. If a transition fails, `TbError::build` constructs a title, details, and filtered history based on the error kind and offset. Printing code extracts a display representation from the tree, optionally hides unnamed nodes, aligns range-permission columns, marks protectors and exposed tags, and writes the formatted tree to stderr.

## Dependencies

This file depends on Tree Borrows `Permission`, `PermTransition`, `LocationState`, `Tree`, `UniIndex`, Miri allocation and span types, `AccessKind`, `ProtectorKind`, and Rust compiler span data. It uses `FxHashMap` for protected-tag formatting.

## Integration points

`tree.rs` uses `DiagnosticInfo`, `TbError`, and `TransitionError` during access traversal, deallocation, wildcard access, and protector release. `mod.rs` exposes debug naming and tree printing through Miri extension hooks. `perms.rs` contributes display names, summaries, endpoints, and relevance filtering for permission transitions.

## Risks

Diagnostics intentionally hide internal `transition_range` values from users while still using them to filter relevant events. Incorrect filtering can omit the transition that explains UB or show unrelated history. Display output includes Unicode line art and alignment assumptions; permission short names and formatter widths must remain synchronized. Debug helper `nth_parent` can be inconsistent under aggressive provenance GC, as noted in the file.

## Test/build signals

Signals include Tree Borrows UI/fail tests checking error titles, details, and histories; debug-print tests for named and unnamed tags; wildcard-error tests; protector UB tests; and successful compilation of `HistoryData` through `MachineStopType` `Send` constraints.
