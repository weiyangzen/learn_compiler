# Research: sources/rust/compiler/rustc_mir_dataflow/src/impls/liveness.rs

## Purpose

`liveness.rs` implements backward live-local analyses. `MaybeLiveLocals` tracks locals that may be used later, while `MaybeTransitiveLiveLocals` ignores uses introduced solely by dead assignments for dead-store elimination.

## Important APIs and Data Structures

- `MaybeLiveLocals` implements `Analysis<Direction = Backward, Domain = DenseBitSet<Local>>`.
- `TransferFunction<'a, I>` visits MIR places and applies `GenKill<Local>`.
- `YieldResumeEffect` handles coroutine resume assignment specially.
- `DefUse::{Def, Use, PartialWrite, NonUse}` classifies place contexts.
- `MaybeTransitiveLiveLocals` carries `always_live` and `debuginfo_locals` sets.
- `MaybeTransitiveLiveLocals::can_be_removed_if_dead` identifies removable store destinations.

## Control Flow

Backward transfer visits statements and terminators. A full direct assignment kills the local, reads gen the local, partial writes are not full defs, and indirect writes count as uses of the pointer local. Successful call/inline-asm return destinations are killed only on return edges, not unwind edges; yield resume places are handled by `YieldResumeEffect`.

The transitive variant checks whether a statement is a removable dead store. If the destination local is not live and not always-live, it skips visiting that statement so RHS uses do not become live solely because of a dead assignment.

## Dependencies

The file depends on MIR visitor `PlaceContext`, mutating/non-mutating use contexts, `CallReturnPlaces`, `TerminatorEdges`, `DenseBitSet`, and framework `Analysis`, `Backward`, and `GenKill`.

## Integration Points

`MaybeLiveLocals` is exposed through `impls` and used by `rustc_peek` liveness tests. `MaybeTransitiveLiveLocals` is tailored for dead store elimination and should be paired with borrowed-local information for storage or coroutine decisions.

## Risks

The analysis is field-insensitive; assigning to `x.0` does not fully define `x`. Existing references are not tracked as future uses, so consumers must account for `MaybeBorrowedLocals` where aliases matter. Call, asm, and yield return-place semantics are edge-specific and unsound if applied on unwind paths.

## Test and Build Signals

Signals include MIR dataflow liveness UI tests, dead-store-elimination tests, coroutine yield/resume tests, and call-unwind behavior. Exhaustive `PlaceContext` matching helps catch MIR visitor API changes.
