# Research: sources/rust/compiler/rustc_infer/src/infer/opaque_types/table.rs

## Purpose

This file implements the mutable storage table for provisional opaque hidden types, including snapshot undo support and separate handling for duplicate entries.

## Important APIs/data structures

- `OpaqueTypeStorage` stores a unique lookup map from `OpaqueTypeKey` to `ProvisionalHiddenType` plus a `duplicate_entries` vector.
- `OpaqueTypeStorageEntries` captures entry counts for later reevaluation checks.
- `OpaqueTypeTable<'a, 'tcx>` provides logged mutable access to storage.
- `OpaqueTypeTable::register` inserts or replaces a unique hidden type and records undo data.
- `OpaqueTypeTable::add_duplicate` records a duplicate hidden type entry and its undo log marker.

## Control flow

Normal registration checks the lookup table. If the key already exists, the old provisional type is replaced, logged, and returned to the caller for equality enforcement. If the key is new, it is inserted and logged with no previous value. Duplicate insertion bypasses the lookup table and appends to `duplicate_entries`. Snapshot rollback calls `remove` or `pop_duplicate_entry` to restore the storage.

## Dependencies

The table uses `FxIndexMap` for stable keyed storage, `InferCtxtUndoLogs` and `UndoLog` for rollback, `OpaqueTypeKey`, `ProvisionalHiddenType`, `Ty`, and `rustc_type_ir::inherent::OpaqueTypeStorageEntries`.

## Integration points

`InferCtxtInner::opaque_types` wraps this storage with undo logging. `opaque_types/mod.rs` uses `register` to record hidden type inference and then equates returned previous hidden types. Canonicalization and reevaluation logic use entry counts and lookup-table iteration.

## Risks

The storage has two entry classes with different semantics. Code that only iterates the lookup table can miss duplicates, while code that canonicalizes should intentionally ignore duplicates. `remove` uses `swap_remove`, and the source contains a FIXME questioning whether that is correct; changes to ordering could affect diagnostics or canonical behavior. Undo logging must stay in exact sync with every mutation.

## Test/build signals

Signals come from snapshot rollback tests, opaque type duplicate-definition tests, canonical query reevaluation behavior, and debug/drop checks that catch leaked opaque storage. No standalone tests are present in this file.
