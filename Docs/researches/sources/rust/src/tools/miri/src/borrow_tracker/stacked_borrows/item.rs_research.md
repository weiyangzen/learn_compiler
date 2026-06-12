# Research: sources/rust/src/tools/miri/src/borrow_tracker/stacked_borrows/item.rs

## Purpose

`item.rs` defines the compact per-location entry used by Stacked Borrows stacks. Each `Item` records the pointer tag that owns a permission, the permission kind, and a fast "might be protected" bit used to avoid frequent global protector lookups.

## Important APIs/data structures

- `Item(u64)` is a packed representation with 61 bits for `BorTag`, 2 bits for `Permission`, and 1 bit for the protector hint.
- `Item::new(tag, perm, protected)` constructs a packed stack item and debug-checks round-tripping.
- `Item::tag()`, `Item::perm()`, and `Item::protected()` unpack individual fields.
- `Item::set_permission()` mutates only the permission bits, used when reads disable `Unique` items.
- `Permission` has four states: `Unique`, `SharedReadWrite`, `SharedReadOnly`, and `Disabled`.

## Control flow

Construction asserts that the tag fits within `TAG_MASK`, shifts the permission and protector flag into their fields, and combines them into the stored `u64`. Accessors mask and shift back into Rust-level values. Permission conversion is private to this file, so callers use typed enum values rather than raw bit patterns.

## Dependencies

The file depends on `crate::borrow_tracker::BorTag` for provenance tags and `std::fmt` for the custom debug output. It is consumed by the Stacked Borrows `Stack` and module-level access logic.

## Integration points

`Stack` stores `Vec<Item>` values and relies on cheap copies, equality, hashing, and debug formatting. The core Stacked Borrows logic calls `perm()` to decide access compatibility, `tag()` to match provenance, `protected()` before consulting global protector state, and `set_permission()` when a read turns `Unique` into `Disabled`.

## Risks

The bit layout is performance-sensitive and assumes `BorTag` fits in 61 bits. Any change to tag size, permission count, or bit constants must preserve non-overlap. The protector field is only a hint: false must mean definitely unprotected, while true only means the global protected-tag map might contain the tag.

## Test/build signals

Useful signals include successful Miri builds with Stacked Borrows enabled, debug assertions in `Item::new`, access tests that disable `Unique` without corrupting tags, and protector tests showing that protected items still trigger checks only through the global map.
