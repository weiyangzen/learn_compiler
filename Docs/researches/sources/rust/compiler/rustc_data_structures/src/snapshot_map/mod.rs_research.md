# Research: sources/rust/compiler/rustc_data_structures/src/snapshot_map/mod.rs

## Purpose
`SnapshotMap` is a hash map wrapper with undo-log-backed snapshots, supporting speculative inserts/removes that can be committed or rolled back.

## Important APIs/Data Structures
Type aliases include `SnapshotMapStorage` and `SnapshotMapRef`. `SnapshotMap<K, V, M, L>` stores a map, undo log, and marker. `UndoLog` records `Inserted`, `Overwrite`, and `Purged`. APIs include `insert`, `remove`, `get`, `clear`, `snapshot`, `commit`, `rollback_to`, `with_log`, and indexing by key.

## Control Flow
Mutating operations update the underlying `FxHashMap` and push inverse operations to the undo log. `rollback_to` asks the undo log to replay reversals against the map. `commit` discards snapshot boundaries without reverting map contents.

## Dependencies
The module uses `FxHashMap` and `ena::undo_log` traits/types re-exported by the crate root.

## Integration Points
Compiler inference and constraint-solving code can use this for nested speculative state. `with_log` lets callers borrow a map while supplying an external log.

## Risks
Snapshots must be rolled back or committed in stack discipline; out-of-order rollback can panic as tested. `clear` clears both map and log, so it should not be used inside an active snapshot unless that reset is intended.

## Test/Build Signals
Tests cover basic rollback, out-of-order snapshot panic, and nested commit followed by rollback.
