# Research: sources/rust/compiler/rustc_mir_transform/src/dead_store_elimination.rs

## Purpose

`dead_store_elimination.rs` removes assignments whose destinations are dead and opportunistically turns call argument copies into moves when the source local is no longer needed. The pass is designed around destination propagation's needs and must remain idempotent before and after dest-prop iterations.

## Important APIs and Data Structures

- `eliminate(tcx, body)` performs the optimization and returns whether statements were removed.
- `DeadStoreElimination::{Initial, Final}` names two pass instances.
- The pass uses `MaybeTransitiveLiveLocals`, `LivenessTransferFunction`, `borrowed_locals`, and `debuginfo_locals`.
- Patches are stored as statement locations to nop and call operand indices to convert to moves.

## Control Flow

The pass computes borrowed locals and debuginfo locals, runs liveness to fixpoint, then traverses blocks in preorder. For call terminators, it simulates liveness from the block end backwards across arguments and records copy operands that can become moves, avoiding borrowed/live locals, destination index projections, and packed projections. For statements, it asks `MaybeTransitiveLiveLocals::can_be_removed_if_dead()` whether a dead destination makes the statement removable, checks liveness before the primary effect, and records a nop patch with debuginfo handling. It then applies nops and call operand rewrites, removes unused storage annotations, and strips nops if anything was eliminated.

## Dependencies

The file depends on MIR visitors and bodies, liveness dataflow implementations, debuginfo local analysis, borrowed local analysis, `UsedInStmtLocals`, `most_packed_projection`, and `TyCtxt`.

## Integration Points

Destination propagation depends on DSE's idempotence and cleanup behavior. The pass has initial and final names so the pipeline can run it around other optimizations. It coordinates with debuginfo by preserving assignments needed for complete debug information unless it knows how to retain the debug info.

## Risks

Changing removal criteria can break dest-prop assumptions. Converting copies to moves is unsafe if the source can be observed later, is borrowed, appears in destination index projections, or involves disaligned packed fields. Debug info handling is delicate: the assertion requires removed statements to either drop debug info safely or be debuginfo statements. Liveness precision controls both missed optimizations and soundness.

## Test and Build Signals

Tests should cover dead assignments, live assignments, borrowed locals, debuginfo locals, packed fields, call argument copy-to-move conversion, destination index projections, and repeated DSE/dest-prop idempotence. MIR dumps should show nops stripped only after successful elimination.
