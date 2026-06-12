# Research: sources/rust/compiler/rustc_mir_transform/src/dest_prop.rs

## Purpose

`dest_prop.rs` implements destination propagation, a MIR optimization that merges locals involved in redundant `dest = src` moves/copies when their storage can soundly be unified. It removes needless shuffling by replacing one local with another and deleting resulting self-assignments/storage markers.

## Important APIs and Data Structures

- `DestinationPropagation` implements `crate::MirPass`.
- `Candidates` and `FindAssignments` collect local-to-local copy/move assignment candidates.
- `RelevantLocals` shrinks candidate locals into a smaller union-find domain.
- `Merger` rewrites locals and removes storage markers/self-assignments.
- `save_as_intervals()` converts `MaybeLiveLocals` entry states into a sparse interval matrix over `TwoStepIndex`.
- `TwoStepIndex` models before/after statement positions in reverse point order.

## Control Flow

At MIR opt level 2, the pass computes borrowed locals, finds same-type local assignment candidates excluding borrowed locals, runs `MaybeLiveLocals`, stores relevant liveness as intervals, and then considers each candidate. If the source and destination representatives have disjoint live ranges, it chooses a rename direction that preserves required locals such as arguments and return place, unions the representatives, and merges interval rows. If any merge occurred, `Merger` visits the body, replaces locals with their representative originals, nops storage live/dead for merged locals, and nops copy/move self-assignments created by replacement.

## Dependencies

The file depends on MIR visitors, union-find, dense bitsets, sparse interval matrices, `MaybeLiveLocals`, `DefUse`, `DenseLocationMap`, dataflow entry states, `MirDumper`, and tracing. It also uses borrowed-local analysis from `rustc_mir_dataflow`.

## Integration Points

Dead-store elimination is designed around this pass and should run with it to clean nops and unused locals. Later `SimplifyCfg` and `SimplifyLocals` are recommended because this pass leaves nops and dead locals. MIR dump integration can emit liveness data under `DestinationPropagation-dataflow`.

## Risks

Soundness depends on only merging constant, same-type, unborrowed locals with disjoint live ranges. The implementation currently only handles bare locals, not projected places. Required locals must not be renamed away. The half-statement liveness model intentionally marks writes as live for at least half a statement to avoid conflicts in interleaved read/write rvalues. Any change to candidate collection, interval generation, or union representative choice can introduce miscompilations.

## Test and Build Signals

Tests should cover same-type local copies, subtype/type mismatch skips, borrowed locals, arguments and return place, partial writes, call operands, aggregate rvalues with interleaved reads/writes, storage marker removal, self-assignment deletion, and stress cases with large blocks. MIR dumps can verify interval liveness and chosen merges.
