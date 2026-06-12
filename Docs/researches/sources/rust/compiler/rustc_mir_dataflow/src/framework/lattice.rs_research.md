# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/lattice.rs

## Purpose

`lattice.rs` defines lattice traits and common lattice domains used by MIR dataflow analyses.

## Important APIs and Data Structures

- `JoinSemiLattice` provides in-place least-upper-bound `join`.
- `HasBottom` and `HasTop` expose extremal elements for value-style domains.
- `DenseBitSet` and `MixedBitSet` implement set-union joins.
- `FlatSet<T>` models bottom, one incomparable concrete element, and top.
- `MaybeReachable<T>` adds an unreachable bottom-like state around another lattice.

## Control Flow

Bitset joins union the other set into `self`. `FlatSet::join` keeps top stable, ignores bottom from the other side, preserves equal elements, and otherwise moves to top. `MaybeReachable::join` ignores unreachable incoming states, clones reachable incoming states into unreachable receivers, and delegates to the wrapped lattice for two reachable states.

## Dependencies

The file depends on `rustc_index` bitset/index traits and the framework `BitSetExt` abstraction.

## Integration Points

`Analysis::Domain` must implement `JoinSemiLattice`. `MaybeInitializedPlaces` uses `MaybeReachable<MixedBitSet<_>>`; `value_analysis` uses `HasBottom`, `HasTop`, and `JoinSemiLattice` for generic per-place values.

## Risks

The framework assumes joins are monotone and eventually converge; bad domain implementations can make fixpoint iteration nonterminating or unsound. `MaybeReachable` treats unreachable as distinct from a reachable all-bottom mapping, which consumers must account for.

## Test and Build Signals

Signals include convergence of analyses, stable results under repeated joins, and compiler tests for unreachable blocks and value-analysis bottom/top behavior. Type checking catches domains that fail trait bounds.
