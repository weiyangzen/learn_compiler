# Research: sources/rust/src/tools/miri/src/borrow_tracker/stacked_borrows/mod.rs

## Purpose

`mod.rs` is the high-level Stacked Borrows implementation for Miri. It defines allocation-level borrow-stack state, retag policy for references, raw pointers, and boxes, and the hooks that run before reads, writes, deallocations, retags, exposure, and debug printing.

## Important APIs/data structures

- `AllocState = Stacks` makes Stacked Borrows allocation state a `Stacks` value.
- `Stacks` stores a `DedupRangeMap<Stack>`, allocation history for diagnostics, and `exposed_tags` for wildcard provenance.
- `NewPermission` describes retag results, either uniform across a range or freeze-sensitive across `UnsafeCell` boundaries.
- `NewPermission::from_ref_ty()` and `from_box_ty()` encode the borrow model policy for `&mut`, `&`, raw pointers, and global `Box`.
- `Permission::grants()` defines the core access predicate.
- `Stack::access()`, `dealloc()`, and `grant()` implement the per-location stack algorithm.
- `Stacks::before_memory_read()`, `before_memory_write()`, and `before_memory_deallocation()` connect the algorithm to Miri memory hooks.
- `EvalContextExt` exposes `sb_retag_ptr_value`, `sb_protect_place`, `sb_expose_tag`, and `print_stacks`.

## Control flow

For a memory access, `Stacks::for_each` splits the requested allocation range into deduplicated stack ranges and builds diagnostics for each range. `Stack::access` finds the granting item, removes or disables incompatible entries above it, checks protectors on invalidated items, records invalidations, and collapses to an unknown bottom when wildcard or unknown provenance makes the exact stack unknowable.

Retagging determines `NewPermission` from the pointer type and retag mode, creates a fresh tag, logs creation for diagnostics, records protectors in both frame and global state, and then grants the new `Item` across the allocation range. Freeze-sensitive retags use `visit_freeze_sensitive` so frozen bytes receive `SharedReadOnly` and interior-mutable bytes receive `SharedReadWrite`. Retag accesses also notify the data race model when they imply non-atomic reads or writes.

## Dependencies

This module depends on the local `diagnostics`, `item`, and `stack` modules; Miri interpreter types and allocation metadata; `GlobalStateInner`, `AccessKind`, and `ProtectorKind`; Rust type layout and mutability queries; `DedupRangeMap`; and Miri's vector-clock data race tracker.

## Integration points

The file is the main bridge between Miri machine hooks and Stacked Borrows internals. It integrates with allocation creation, memory read/write/deallocation callbacks, retag statements, in-place function passing protection, exposed-pointer tracking, pointer-tag diagnostics, provenance GC through `remove_unreachable_tags`, and `VisitProvenance`.

## Risks

Retag policy is subtle: wrong access/protector choices can make Miri either miss UB or reject valid Rust. Wildcard and unknown-bottom handling intentionally loses precision; mistakes can corrupt future permission checks. Protected tags are duplicated in frame and global state for performance, so insertion and removal paths must stay synchronized. Freeze-sensitive handling must match `UnsafeCell` layout, and data-race notifications must remain consistent with retag-induced reads and writes.

## Test/build signals

Signals include Miri Stacked Borrows pass/fail suites, protector and `noalias` tests, raw-pointer exposure tests, zero-sized retag cases, `UnsafeCell`/freeze-sensitive retag tests, GC tests for unreachable tags, and builds with diagnostics and optional stack-cache features.
