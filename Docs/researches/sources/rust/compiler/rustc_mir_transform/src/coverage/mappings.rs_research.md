# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/mappings.rs

## Purpose

`mappings.rs` converts refined source spans and branch markers into MIR coverage `Mapping` records. It coordinates expansion-tree construction, ordinary code-span extraction, and branch-span extraction.

## Important APIs and Data Structures

- `MappingsError` distinguishes `NoMappings` from expansion tree sort failure.
- `ExtractedMappings` wraps the final `Vec<Mapping>`.
- `extract_mappings_from_mir(tcx, mir_body, hir_info, graph)` is the main entry point.
- `resolve_block_markers()` maps `BlockMarkerId` values to their enclosing MIR `BasicBlock`.
- `extract_branch_mappings()` emits `MappingKind::Branch { true_bcb, false_bcb }`.

## Control Flow

The main function builds an expansion tree, calls `extract_refined_covspans()` to add ordinary code mappings, then appends branch mappings. Branch extraction first requires `coverage_info_hi`, resolves all block-marker statements in MIR, rejects branches from non-root body expansion contexts, and maps true/false block markers through MIR basic blocks into coverage BCBs. If no mappings are produced, it returns `MappingsError::NoMappings` so instrumentation can skip the function.

## Dependencies

The file depends on MIR coverage types (`CoverageInfoHi`, `CoverageKind`, `Mapping`, `MappingKind`, `BranchSpan`, `BlockMarkerId`), `IndexVec`, `TyCtxt`, `ExpnKind`, local `expansion`, `CoverageGraph`, `ExtractedHirInfo`, and span refinement from `spans.rs`.

## Integration Points

`coverage/mod.rs` calls this before counter preparation and stores the resulting mappings in `FunctionCoverageInfo`. `spans.rs` contributes `MappingKind::Code`. Branch data comes from earlier coverage branch marker insertion via `coverage_info_hi` and `CoverageKind::BlockMarker`. Later query/codegen stages interpret BCBs in mappings to assign concrete counter IDs.

## Risks

Missing or optimized-away block markers cause branch mappings to be silently skipped via `try`/`Option` flow. Branch spans from expansions are currently ignored to reduce macro noise, which can omit branch coverage for expanded constructs. Returning `NoMappings` skips the whole function, so span extraction failures can suppress both code and branch coverage. The mapping from marker to BCB depends on `CoverageGraph` retaining the marker's basic block.

## Test and Build Signals

Signals include coverage tests with branch markers, macro-generated branches, functions with no usable spans, and debug logs for `MappingsError`. Branch coverage should show true and false BCBs matching marker placement. A tree sort failure from `expansion::build_expn_tree()` should be visible as a skipped function with debug logging.
