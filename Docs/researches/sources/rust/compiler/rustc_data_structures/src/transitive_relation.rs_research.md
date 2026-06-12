# Research: sources/rust/compiler/rustc_data_structures/src/transitive_relation.rs

## Purpose

`transitive_relation.rs` builds and queries a finite directed relation plus its transitive closure. It supports reachability, minimal upper bounds, parent selection in lattice-like graphs, postdominating upper bounds, strongly connected component representatives, and mapping between element domains.

## Important APIs/Data Structures

`TransitiveRelationBuilder<T>` owns an `FxIndexSet<T>` of elements and an `FxHashSet<Edge>` of base edges. `TransitiveRelation<T>` freezes the builder and caches a `BitMatrix` closure. Public builder APIs include `add`, `elements`, `is_empty`, `maybe_map`, and `freeze`. Query APIs include `contains`, `reachable_from`, `minimal_upper_bounds`, `postdom_upper_bound`, `mutual_immediate_postdominator`, `parents`, `minimal_scc_representative`, `base_edges`, and `maybe_map`.

## Control Flow

Elements are assigned stable insertion indices as edges are added. `freeze` repeatedly inserts each base edge into a bit matrix and unions each target row into the source row until no changes remain. Queries translate elements to indices, operate on the frozen closure, then map indices back to elements. Minimal upper bounds intersect reachable sets, call `pare_down`, reverse and pare down again, and return candidates in stable index order.

## Dependencies

The module depends on `rustc_index::bit_set::BitMatrix`, `crate::frozen::Frozen`, and `crate::fx::{FxHashSet, FxIndexSet}`. Generic element types must generally be `Eq + Hash + Copy`, with `Clone + Debug` required for mapped relations.

## Integration Points

This relation utility is suitable for compiler analyses that model partial orders or reachability, including region/lattice-like computations where a single predictable upper bound is sometimes needed even when no true least upper bound exists.

## Risks

The closure computation is iterative and matrix-based, so memory and time scale with the square of the number of elements. Cycles are allowed, but minimal-bound behavior chooses representatives by internal index order. The `pare_down` algorithm depends on candidate ordering for deterministic results.

## Test/Build Signals

The paired test module covers one-step and multi-step reachability, minimal upper bounds, no-best-choice cases, SCCs, postdominating upper bounds, parents, and SCC representative selection. Build success also checks `Frozen` deref and `BitMatrix` APIs.
