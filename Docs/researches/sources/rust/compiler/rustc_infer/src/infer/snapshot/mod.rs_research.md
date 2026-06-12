# Research: sources/rust/compiler/rustc_infer/src/infer/snapshot/mod.rs

## Purpose
This file coordinates snapshots for the inference context. A snapshot captures undo-log position, region-constraint state, and the current universe so inference mutations can be committed or rolled back atomically.

## Important APIs/Data Structures
`CombinedSnapshot` contains the general undo snapshot, a `RegionSnapshot`, and the universe value. `VariableLengths` records counts for region, type, int, float, and const variables for use by fudging. `InferCtxt` methods include `in_snapshot`, `num_open_snapshots`, `commit_if_ok`, `probe`, `region_constraints_added_in_snapshot`, and `opaque_types_added_in_snapshot`.

## Control Flow
`start_snapshot` opens the undo log, snapshots region-specific state, and records the universe. `rollback_to` restores the universe, reverses logged mutations, and restores region flags. `commit_from` commits only the undo-log snapshot; region and universe snapshots are discarded because changes become permanent. `commit_if_ok` commits on `Ok` and rolls back on `Err`; `probe` always rolls back after running the closure.

## Dependencies
The file depends on `UndoLogs` from `rustc_data_structures`, `ty::UniverseIndex`, region snapshot support, and the local `undo_log` and `fudge` submodules.

## Integration Points
Most speculative inference operations use `probe` or `commit_if_ok`. Leak checking and other callers use snapshot queries to detect whether region constraints or opaque types were added in a speculative block.

## Risks
Snapshots must obey stack discipline and consume every `CombinedSnapshot`. Universe restoration is as important as table rollback; leaking a newer universe after rollback would make later nameability checks wrong. Region storage has state outside the general undo log, so both rollback paths must stay in sync.

## Test/Build Signals
Signals include any compiler tests involving speculative trait solving, coercion probing, rollback after failed inference, and universe-sensitive HRTB behavior. Build failures catch API drift in snapshot consumers.
