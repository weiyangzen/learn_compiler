# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/graphviz.rs

## Purpose

`graphviz.rs` provides Graphviz/DOT rendering for borrow-checker region inference data. It exposes debugging dumps for both the raw region outlives constraint graph and the SCC-condensed constraint graph, attaching region names, origins, universes, and constraint locations to node and edge labels.

## Important APIs and Data Structures

- `RegionInferenceContext::dump_graphviz_raw_constraints()` renders every `RegionVid` and raw `OutlivesConstraint`.
- `RegionInferenceContext::dump_graphviz_scc_constraints()` renders `ConstraintSccIndex` nodes and SCC successor edges.
- `RawConstraints` implements `rustc_graphviz::Labeller` and `GraphWalk` over `RegionVid` nodes and `OutlivesConstraint` edges.
- `SccConstraints` implements the same traits over SCC nodes and `(ConstraintSccIndex, ConstraintSccIndex)` edges.
- `render_region_vid()`, `render_outlives_constraint()`, and `render_universe()` provide label text for region variables, origins, external names, placeholder/existential status, and source locations.

## Control Flow

The raw dump wraps the current `RegionInferenceContext` in `RawConstraints` and delegates to `dot::render`. The graph walk enumerates all region definitions as nodes and the raw outlives constraints as edges. A constraint `sup: sub` is rendered as `sup -> sub`, matching the direction in which region values flow during inference.

The SCC dump first builds an `IndexVec` from each SCC to the `RegionVid`s it contains, then renders all SCCs and their successor relations from `constraint_sccs`. Node labels summarize each SCC as a set of rendered region variables.

## Dependencies

This file depends on `rustc_graphviz`, `itertools::Itertools`, `TyCtxt`, `UniverseIndex`, `RegionVid`, `ConstraintSccIndex`, `OutlivesConstraint`, `Locations`, `ConstraintCategory`, and the surrounding `region_infer` module. It also relies on region definitions containing `NllRegionVariableOrigin`, universe data, and optional external names.

## Integration Points

The dump methods are methods on `RegionInferenceContext`, so they integrate directly with region inference diagnostics and debug output. They are used by surrounding dump machinery to make raw constraints and SCC condensation inspectable when debugging NLL failures or `#[rustc_regions]`-style output.

## Risks

Graph direction is intentionally tied to inference data flow; reversing `source` and `target` would make debugging misleading. Label rendering assumes placeholder and existential origins are exhaustive, and `NamedForPrinting` is treated as an internal bug. SCC labels allocate joined strings and are for diagnostics only, so they should not be introduced into hot solver paths.

## Test and Build Signals

Build signals are successful compilation of `rustc_borrowck` with the `rustc_graphviz` trait implementations type-checking. Runtime/debug signals include valid DOT output for raw and SCC graphs, readable region labels for free, placeholder, and existential regions, and edge labels that distinguish `Locations::All`, single MIR locations, and unnameable-placeholder constraints.
