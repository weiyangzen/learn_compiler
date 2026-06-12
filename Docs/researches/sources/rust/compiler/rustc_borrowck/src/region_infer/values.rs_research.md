# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/values.rs

## Purpose

`values.rs` defines the data structures used to represent where regions are live and what elements each inferred region value contains. Region values combine CFG points, root universal regions, and placeholder regions; liveness values track initial point-based region liveness and optional Polonius live-loan data.

## Important APIs and Data Structures

- `RegionElement` is the displayed/value-level enum for `Location`, `RootUniversalRegion`, and `PlaceholderRegion`.
- `LivenessValues` stores either per-point liveness in `SparseIntervalMatrix<RegionVid, PointIndex>` or coarse `live_regions` for promoteds, plus optional `LiveLoans`.
- `PlaceholderIndices` maps `ty::PlaceholderRegion` values to dense `PlaceholderIndex` indices.
- `RegionValues<'tcx, N>` stores per-row point intervals, free-region bitsets, and placeholder bitsets.
- `ToElementIndex` abstracts adding/testing a `Location`, `RegionVid`, or placeholder region in a `RegionValues` row.
- `pretty_print_points` and `pretty_print_region_elements` format compact debug output.

## Control Flow

Liveness computation creates either exact point tracking with `with_specific_points` or coarse tracking with `without_specific_points`. Locations and point sets are inserted per region, and later merged into `RegionValues` rows by `merge_liveness`.

`RegionValues::new` sizes the point matrix from `DenseLocationMap`, free-region matrix from the number of universal regions, and placeholder matrix from `PlaceholderIndices`. Region solving then uses `add_element`, `add_all_points`, and `add_region` to grow rows. Query methods test containment, find missing statement indices, iterate contained locations/universal regions/placeholders, and compare point supersets.

Pretty printing chains location, free-region, and placeholder elements and compresses contiguous MIR locations within a basic block into ranges.

## Dependencies

The file depends on `DenseLocationMap`, `PointIndex`, MIR `Location` and `BasicBlock`, `RegionVid`, `SparseIntervalMatrix`, `SparseBitMatrix`, `IntervalSet`, `FxIndexSet`, Polonius `LiveLoans`, and borrow indices.

## Integration Points

`RegionInferenceContext` owns `LivenessValues` and `RegionValues<ConstraintSccIndex>`, using them to seed free regions, propagate SCC constraints, check outlives/equality, search diagnostics, and answer consumer APIs. `RegionCtxt` for opaque types reuses `RegionValues` with SCC rows but only seeds universal-region elements. Polonius next records live loans through `LivenessValues`.

## Risks

Exact and coarse liveness modes are intentionally exclusive; calling point-specific methods on coarse promoted data panics. Placeholder containment depends on all placeholders being pre-registered in `PlaceholderIndices`. `first_non_contained_inclusive` assumes point indices for a block align with statement offsets. Pretty printing assumes iteration order groups contiguous locations usefully.

## Test and Build Signals

Signals include correct NLL liveness propagation, no panics for promoted bodies using coarse mode, accurate region containment queries in diagnostics and consumers, valid Polonius live-loan checks only when data is recorded, and compact stable debug output for region values.
