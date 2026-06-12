# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/snapshot/mod.rs

## Purpose

This file provides snapshot control for the next-solver inference context. It coordinates the general inference undo log, region constraint snapshots, and universe restoration so speculative inference can be committed or rolled back consistently.

## Important APIs and Data Structures

- `CombinedSnapshot` combines an `undo_log::Snapshot`, a `RegionSnapshot`, and the current `UniverseIndex`.
- `VariableLengths` records counts of region, type, int, float, and const variables for fudging.
- `InferCtxt::start_snapshot`, `rollback_to`, and `commit_from` implement core snapshot lifecycle.
- `InferCtxt::commit_if_ok` commits only successful fallible operations.
- `InferCtxt::probe` always rolls back after executing a closure.
- `region_constraints_added_in_snapshot` and `opaque_types_added_in_snapshot` inspect changes since a snapshot.

## Control Flow

`start_snapshot` borrows inference internals, starts the global undo snapshot, starts a region-constraint snapshot, and records the current universe. `rollback_to` restores the universe, reverses undo-log entries to the snapshot point, and rolls back region-specific state. `commit_from` commits the global undo snapshot; region constraint data is left as current state. `commit_if_ok` wraps this lifecycle for `Result`, while `probe` always rolls back.

## Dependencies

The file depends on `ena::undo_log::UndoLogs`, `rustc_type_ir::UniverseIndex`, tracing, local `InferCtxt`, `region_constraints::RegionSnapshot`, and `snapshot::undo_log`.

## Integration Points

All inference tables record undo data through the shared undo log defined in `undo_log.rs`. Region constraints maintain additional snapshot state for `any_unifications`. `fudge.rs` relies on `variable_lengths` and `probe`. Solver and relation code use `commit_if_ok` and `probe` to evaluate speculative candidates safely.

## Risks

Rollback must restore the universe before later code creates new variables; failing to do so can leak universe state from failed probes. Region constraints use both the global undo log and a separate `RegionSnapshot`, so the two must remain synchronized. `commit_from` ignores the region snapshot object, which is correct only because committing leaves region state in place.

## Test and Build Signals

Signals include nested snapshot stack behavior, root snapshot cleanup, universe restoration after rollback, `commit_if_ok` committing only successful closures, `probe` leaving no mutations, and change-detection methods correctly reporting region constraints and opaque type additions.
