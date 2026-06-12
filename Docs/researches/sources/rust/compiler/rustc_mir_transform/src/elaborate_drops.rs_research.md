# Research: sources/rust/compiler/rustc_mir_transform/src/elaborate_drops.rs

## Purpose
`elaborate_drops.rs` implements the required MIR pass that turns high-level `Drop` terminators into explicit drop-glue control flow guarded by initialization state. MIR construction can place `Drop` terminators where a destructor may need to run, but the operand may be partly or wholly uninitialized. This pass uses move-path dataflow to decide whether each drop is dead, unconditional, conditional on a flag, or open over multiple fields, then patches the body accordingly.

## Important APIs and Data Structures
- `ElaborateDrops` is the `MirPass` entry point. It is required and runs with `ty::TypingEnv::post_analysis`.
- `MoveData::gather_moves` records move paths only for types needing drop, using `ty.needs_drop`.
- `MaybeInitializedPlaces` and `MaybeUninitializedPlaces` provide the paired dataflow facts used to classify drops.
- `compute_dead_unwinds` identifies cleanup unwind edges from drops that cannot actually drop anything.
- `InitializationData` owns the two `ResultsCursor`s and exposes `seek_before` and `maybe_init_uninit`.
- `ElaborateDropsCtxt` implements `DropElaborator` for `MovePathIndex` paths and owns `drop_flags: IndexVec<MovePathIndex, Option<Local>>` plus a `MirPatch`.
- `DropStyle`, `DropFlagMode`, `Unwind`, and `elaborate_drop` are imported from `crate::elaborate_drop` and drive the actual expanded control flow.

## Control Flow
`run_pass` gathers move data, computes initialized dataflow, records dead unwind edges, computes uninitialized dataflow with those unwind edges skipped, and constructs an `ElaborateDropsCtxt`. `elaborate` first collects which move paths need runtime drop flags, then expands `Drop` terminators, then inserts assignments that initialize and update those flags at function entry, returns from calls, argument entry, and ordinary locations.

During `collect_drop_flags`, exact move-path drops are scanned at their terminator location. Any child path that is both maybe initialized and maybe uninitialized gets a boolean temporary. Parent-only lookup results are accepted only for deref temps or initialized parent paths; otherwise the pass emits a delayed bug. During `elaborate_drops`, non-droppable places are replaced with `Goto`, exact paths are passed to `elaborate_drop`, and non-replace drops of untracked values are considered a compiler bug.

## Dependencies
The pass depends on `rustc_mir_dataflow` move-path and drop-flag utilities, MIR body mutation through `MirPatch`, type queries from `TyCtxt`, and ABI index types from `rustc_abi`. It also depends on the sibling `elaborate_drop` module for generic drop elaboration mechanics and on `tracing` instrumentation for debugging.

## Integration Points
This is a phase-transition pass from analysis MIR toward runtime MIR. Later MIR passes can assume remaining `Drop` terminators correspond to actual drop glue rather than maybe-drops over uninitialized places. `EraseDerefTemps` is relevant because this file explicitly tolerates untracked drops of locals still marked as deref temps. The pass also interacts with cleanup/unwind construction through `MirPatch` helper blocks for resume, unreachable cleanup, and terminate paths.

## Risks
The main correctness risks are unsound drop-flag updates, misclassification of partially initialized aggregates, and incorrect unwind-edge pruning. The code mitigates this by using both initialized and uninitialized dataflow, by handling all children for deep drops, and by avoiding dataflow updates inside newly generated drop-elaboration blocks. Parent move-path lookup is intentionally strict because dropping an untracked place behind a reference would be ill-formed.

## Test and Build Signals
Useful signals are MIR-opt tests around drop elaboration, partial moves, drop-and-replace, cleanup paths, arrays/enums, and types without drop glue. Build-time validation should catch malformed drops through span bugs or delayed bugs. Trace logging on `elaborate_drops`, `compute_dead_unwinds`, `collect_drop_flags`, and `drop_style` is useful when investigating changed CFG or drop-flag behavior.
