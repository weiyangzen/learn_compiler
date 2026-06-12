# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/dump_mir.rs

## Purpose
This file emits region-inference internal state into annotated NLL MIR dumps. It is a debugging and test-support layer for free-region mappings, inferred region values, region liveness, and outlives constraints.

## Important APIs/Data Structures
- `RegionInferenceContext::dump_mir` writes all region dump sections.
- `RegionInferenceContext::for_each_constraint` formats liveness and outlives constraints for dumping.
- `REGION_WIDTH` keeps region columns aligned in textual MIR output.
- It formats `OutlivesConstraint`, `Locations`, and `NllRegionVariableOrigin`.

## Control Flow
`dump_mir` writes free-region mappings for regions whose origin is `FreeRegion`, including classification and universal outlived-by sets. It then writes inferred region values for all regions with max nameable universe data. Finally it emits inference constraints by delegating to `for_each_constraint`.

`for_each_constraint` first prints non-empty liveness sets per region, then collects and sorts outlives constraints by `(sup, sub)` for deterministic output. It formats all-location constraints with source span strings and single-location constraints with MIR locations.

## Dependencies
The file depends on `RegionInferenceContext` internals, universal region relations, SCC data, `LivenessValues` formatting, `OutlivesConstraint`, `Locations`, `TyCtxt`, and source-map span formatting.

## Integration Points
`nll.rs::emit_nll_mir` calls `regioncx.dump_mir` for `-Zdump-mir=nll` and Polonius dump front matter. Graphviz dump routines live elsewhere but complement this textual output.

## Risks
This output is deterministic-test-sensitive. It directly accesses region inference internals, so changes to definitions, liveness storage, or constraint categories can require dump updates. Span formatting may vary with source-map changes.

## Test/Build Signals
Blessed MIR dump tests using `-Zdump-mir=nll` are primary. Build breaks can occur when `RegionInferenceContext` fields or `OutlivesConstraint` structure changes.
