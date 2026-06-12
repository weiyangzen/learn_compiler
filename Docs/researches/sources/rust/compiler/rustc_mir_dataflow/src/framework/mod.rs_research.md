# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/mod.rs

## Purpose

`framework/mod.rs` is the public core of the MIR dataflow framework. It defines the `Analysis` trait, the fixpoint solver, gen/kill helpers, effect indexing, module exports, and common bitset abstractions.

## Important APIs and Data Structures

- `Analysis<'tcx>` declares `Domain`, `Direction`, `SwitchIntData`, `NAME`, initialization, transfer effects, edge effects, and `iterate_to_fixpoint`.
- `BitSetExt<T>` abstracts membership over `DenseBitSet`, `MixedBitSet`, and wrapped states.
- `SwitchTargetIndex` identifies normal vs otherwise `SwitchInt` edges.
- `GenKill<T>` exposes `gen_`, `kill`, `gen_all`, and `kill_all`.
- `Effect::{Early, Primary}` and `EffectIndex` model the two ordered effects at each statement or terminator.
- The module re-exports cursor, direction, lattice, results, and visitor APIs.

## Control Flow

`iterate_to_fixpoint` allocates bottom entry states for every block, initializes `START_BLOCK`, seeds a work queue in direction-appropriate traversal order, then repeatedly clones a block entry state, applies all effects in the block through `Direction::apply_effects_in_block`, and joins propagated states into target entry states. Changed targets are requeued. After convergence, it optionally writes Graphviz results.

## Dependencies

The file depends on rustc work queues, MIR CFG and terminator types, `TyCtxt`, rustc bitsets, `IndexVec`, tracing, and the sibling framework modules.

## Integration Points

All concrete analyses in `impls` implement `Analysis`. External users consume `Results`, `ResultsCursor`, `visit_results`, `GenKill`, `JoinSemiLattice`, and direction marker types through this module or `lib.rs` re-exports.

## Risks

The solver relies on monotone transfer functions and finite-height domains; the comments explicitly warn nonmonotone analyses may not converge. Backward analyses cannot currently use a non-bottom initialized start block. Edge-specific call and switch effects must be applied only through direction code to preserve unwind and branch semantics.

## Test and Build Signals

Signals include successful convergence for all bundled analyses, no graphviz dump errors under dataflow dump options, and passing framework cursor tests. Build signals include exhaustiveness errors when MIR terminator APIs or effect ordering assumptions change.
