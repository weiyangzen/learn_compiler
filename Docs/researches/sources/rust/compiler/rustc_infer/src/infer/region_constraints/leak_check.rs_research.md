# Research: sources/rust/compiler/rustc_infer/src/infer/region_constraints/leak_check.rs

## Purpose

This file implements the legacy leak check for higher-ranked region reasoning. It detects placeholder regions from newly created universes escaping into places where they cannot be named, allowing early rejection of snapshots that would later produce region errors.

## Important APIs/data structures

- `RegionConstraintCollector::leak_check` is the public entry point.
- `LeakCheck` holds the mini graph, region collector, outer universe, and per-SCC placeholder/universe state.
- `SccUniverse` tracks the minimum universe for an SCC and a representative region causing that minimum.
- `MiniGraph` converts visible region constraints into a directed graph and computes SCCs.
- `LeakCheckNode` and `LeakCheckScc` are dense graph index types.

## Control flow

`leak_check` exits early if no newer universes exist, then builds a `MiniGraph` over either all constraints or only constraints added in a snapshot. Edges model `R1: R2` as `R1 -> R2`. `assign_placeholder_values` walks graph nodes, records each SCC's minimum universe, and detects direct equality between distinct placeholders in newly created universes. `propagate_scc_value` walks SCCs in dependency order, propagating minimum universes and reachable placeholder bounds. It errors when an SCC equal to or required to outlive a placeholder is in a universe that cannot name that placeholder, or when one placeholder must outlive another distinct placeholder.

## Dependencies

The implementation depends on `RegionConstraintCollector` internals, snapshot undo logs, `Constraint::iter_outlives`, `VisibleForLeakCheck`, `Sccs`, `VecGraph`, `FxIndexMap`, `TypeError`, and `RelateResult`.

## Integration points

The leak check is used during higher-ranked subtyping and trait evaluation snapshots for backwards-compatible early decisions. It integrates with the region constraint collector and snapshot system by optionally considering only constraints recorded inside a specific `CombinedSnapshot`.

## Risks

The file comments note that the leak check is retained for compatibility and is not the full modern universe story. It can reject patterns the eventual solver might handle if future implied bounds become more expressive. Sound caching depends on limiting checks to snapshot-added constraints during evaluation. Visibility flags must be correct: `Unreachable` constraints reaching this path panic, and `No` constraints are intentionally ignored.

## Test/build signals

Signals include higher-ranked trait bound tests, leak-check snapshot rollback tests, coherence tests referenced by comments, placeholder universe diagnostics, and debug assertions around verify constraints appearing during higher-ranked operations.
