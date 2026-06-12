# Research: sources/rust/compiler/rustc_mir_dataflow/src/value_analysis.rs

## Purpose

`value_analysis.rs` provides a generic framework for analyses that track abstract values for selected MIR places and their projections. It maps places to value slots, manages reachable/unreachable state, supports assignment/flooding semantics, and formats tracked state.

## Important APIs and Data Structures

- Index types `PlaceIndex` and `ValueIndex` identify place-tree nodes and value slots.
- `StateData<V>` stores non-bottom values by `ValueIndex`.
- `State<V>` wraps `StateData` with an `Unreachable` state and provides assignment, flood, and query helpers.
- `Map<'tcx>` maps locals/projections to `PlaceIndex` and records value slots for scalar-layout places.
- `PlaceCollectionMode::{Full, OnDemand}` controls up-front vs lazy tracking.
- `ValueOrPlace<V>` represents assignment sources.
- `TrackElem::{Field, Variant, Discriminant, DerefLen}` describes trackable projections.
- Utility functions include `iter_fields`, `excluded_locals`, and `debug_with_context`.

## Control Flow

`Map::new` registers eligible locals, optionally collects syntactic use places, propagates projection trees across assignments, creates scalar value slots up to an optional limit, caches descendant value ranges, and trims place roots without values. Assignment propagation mirrors child projections between copied or aggregate-assigned places until a fixpoint.

`State` operations ignore unreachable states. `assign` first floods the target and aliasing places to top, then inserts either a concrete value or copies values from a source place tree. Discriminant and slice-length helpers use synthetic `TrackElem`s. Flooding invalidates parent values, descendants, and enum variant/discriminant siblings that may alias.

## Dependencies

The file depends on MIR visitors, places, projections, rvalues, type and layout queries, ABI field/variant indices, rustc hash/index structures, stack-depth protection, tracing, and lattice traits `JoinSemiLattice`, `HasBottom`, and `HasTop`.

## Integration Points

MIR optimizations can build value analyses on top of `State<V>` and `Map<'tcx>` for scalar constant/value propagation. Debug formatting integrates with dataflow Graphviz output through context-aware state printers. `excluded_locals` prevents tracking locals whose addresses may be observed.

## Risks

Aliasing and invalidation are conservative but subtle, especially around enum variants, discriminants, address-taken locals, and untracked places. Full collection can be bounded by `value_limit`, so analyses must tolerate missing tracked values as top. Assignment copying assumes target and source trees are non-overlapping or identical after flooding.

## Test and Build Signals

Signals include MIR optimization tests using scalar value propagation, enum discriminant tracking, aggregate copies, slice length tracking, address-taken local exclusion, and Graphviz/debug output. Type-layout query failures should degrade to untracked/top behavior rather than panics.
