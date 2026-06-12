# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/fmt.rs

## Purpose

`fmt.rs` supplies context-aware debug formatting for dataflow domains, especially for Graphviz dumps that need meaningful state names and compact diffs.

## Important APIs and Data Structures

- `DebugWithContext<C>` extends `Debug` with `fmt_with` and `fmt_diff_with`.
- `DebugWithAdapter` and `DebugDiffWithAdapter` bridge the trait into standard `fmt::Debug`.
- Implementations cover `DenseBitSet`, `ChunkedBitSet`, `MixedBitSet`, `MaybeReachable`, references, MIR `Local`, `InitIndex`, and `MovePathIndex`.
- `fmt_diff` prints inserted and removed bitset elements using unit-separator-prefixed markers.

## Control Flow

Bitset formatting maps each set index through `DebugWithContext`. Diff formatting compares domains element by element, builds inserted and removed `MixedBitSet`s, and prints only changes. `MaybeReachable` handles transitions between unreachable and reachable states specially.

## Dependencies

The file depends on rustc bitset types, `Idx`, `MaybeReachable`, MIR `Local`, and move-path indices. `MovePathIndex` formatting requires a context implementing `HasMoveData` so indices can print as places.

## Integration Points

Graphviz output uses `DebugWithAdapter` for full states and `DebugDiffWithAdapter` for row diffs. Analyses must provide `DebugWithContext<Self>` domains to participate in dataflow dumps.

## Risks

Diff markers use U+001F as an internal protocol consumed by Graphviz pretty printing; changing them breaks coloring. Bitset domain sizes must match during diffs. Context-sensitive formatting can become misleading if the context does not match the indexed domain.

## Test and Build Signals

Signals include valid `-Z dump-mir-dataflow` DOT output, readable move-path and local names, and absence of panics from mismatched bitset sizes. Changes are indirectly covered by Graphviz dataflow dump tests and compiler debug tooling.
