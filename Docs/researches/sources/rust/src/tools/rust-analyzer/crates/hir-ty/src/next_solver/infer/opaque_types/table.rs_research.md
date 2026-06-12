# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/opaque_types/table.rs

## Purpose
This file implements undo-logged storage for opaque type hidden types inside the inference context. It tracks unique opaque lookup entries and duplicate opaque entries separately.

## Important APIs and Data Structures
- `OpaqueTypeStorage` contains an `FxIndexMap` for unique opaque keys and a vector of duplicate entries.
- `OpaqueTypeStorageEntries` snapshots entry counts and implements rustc's opaque-entry checkpoint trait.
- `OpaqueTypeTable` is a mutable view over storage plus the inference undo log.
- Storage APIs include `remove`, `take_opaque_types`, `num_entries`, `opaque_types_added_since`, `iter_lookup_table`, `iter_duplicate_entries`, and `iter_opaque_types`.
- Table APIs include `register` and `add_duplicate`.

## Control Flow
`register` replaces an existing hidden type for a key or inserts a new key, pushing an undo log entry that records either the previous value or that the key was newly inserted. `add_duplicate` appends to the duplicate vector and records a duplicate undo entry. `remove` is the rollback companion: it restores a previous value or removes a newly inserted key. `opaque_types_added_since` uses stored counts to return entries added after a checkpoint.

## Dependencies
The file depends on `FxIndexMap`, `OpaqueTypeKey`, `Ty`, `OpaqueHiddenType`, `InferCtxtUndoLogs`, `UndoLog`, `ena::undo_log::UndoLogs`, and `rustc_type_ir::inherent::OpaqueTypeStorageEntries`.

## Integration Points
`InferCtxtInner` owns this storage, snapshot undo logs roll it back, canonicalization reads new entries, and inference/solver opaque handling uses the lookup and duplicate iterators for different phases.

## Risks
`remove` contains a FIXME questioning whether `swap_remove` is correct; changing insertion order could matter because entry counts are used for checkpointing. `needs_reevaluation` compares only unique opaque count, not duplicate count. Consumers must choose between lookup-only and all-opaque iterators correctly.

## Test and Build Signals
Relevant signals include snapshot rollback after opaque registration, duplicate opaque entries, checkpoint-based `opaque_types_added_since`, query reevaluation decisions, and ordering-sensitive opaque diagnostics.
