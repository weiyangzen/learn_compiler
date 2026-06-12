# Research: sources/rust/src/tools/miri/src/borrow_tracker/stacked_borrows/stack.rs

## Purpose

`stack.rs` defines the per-location Stacked Borrows stack container and its low-level mutation helpers. It owns the vector of `Item`s, the approximation used after wildcard accesses, and optional cache structures that speed up common stack lookups.

## Important APIs/data structures

- `Stack` stores `borrows: Vec<Item>` and `unknown_bottom: Option<BorTag>`.
- With `stack-cache`, `StackCache` maps recently used `Item`s to stack indices, and `unique_range` bounds where `Unique` items may exist.
- `Stack::new()`, `get()`, `len()`, and `unknown_bottom()` expose basic stack state.
- `Stack::find_granting()` and `find_granting_tagged()` locate an item that grants read or write access.
- `Stack::insert()` adds a new item and repairs cache metadata.
- `Stack::set_unknown_bottom()` forgets exact stack contents below an upper tag bound.
- `Stack::disable_uniques_starting_at()` and `pop_items_after()` implement read and write invalidation mechanics.
- `Stack::retain()` supports provenance garbage collection.

## Control flow

Tagged access first checks the optional cache, then scans the stack from top to bottom for a matching tag with a granting permission. Wildcard access scans for an exposed tag that grants the access, and may fall back to `unknown_bottom`. Inserts update the vector and optional cache/range metadata. Reads disable `Unique` items in a suffix, while writes pop all items after a computed boundary. GC compacts the stack in place while preserving required separators and the bottom/root item.

## Dependencies

The file depends on `Item`, `Permission`, `AccessKind`, `BorTag`, `ProvenanceExtra`, `FxHashSet`, and Miri's `InterpResult` helpers. It relies on `Permission::grants()` from the parent module for access checks.

## Integration points

The higher-level Stacked Borrows module calls this file for grant lookup, inserting reborrow items, invalidating items during access/deallocation, and retaining live tags after provenance GC. Diagnostic closures are passed into invalidation helpers so this low-level file can stay mostly independent of error formatting.

## Risks

The stack invariants are central: stacks should never be empty in normal known-stack operation, tags other than `Untagged` must not duplicate, and `SharedReadOnly` can only have more `SharedReadOnly` above it. Cache repair after insert, pop, unknown-bottom collapse, and GC must stay correct or access checks can become unsound. `unknown_bottom` is intentionally approximate, so bounds must remain conservative.

## Test/build signals

Signals include Stacked Borrows access-order tests, wildcard exposure tests, provenance-GC tests, debug builds with `expensive-consistency-checks`, feature builds with and without `stack-cache`, and workloads that create large stacks where cache behavior matters.
