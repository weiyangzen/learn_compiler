# Research: sources/rust/compiler/rustc_infer/src/infer/lexical_region_resolve/mod.rs

## Purpose

This file implements legacy lexical region resolution. Given region variables, origins, and fully decomposed outlives constraints, it computes final values for region variables and reports concrete, generic-bound, and universe-related region errors.

## Important APIs/data structures

- `resolve` is the entry point; it returns `LexicalRegionResolutions` plus `Vec<RegionResolutionError>`.
- `LexicalRegionResolutions` stores an `IndexVec<RegionVid, VarValue>`.
- `VarValue` represents `Empty(universe)`, concrete `Value(region)`, or `ErrorValue`.
- `RegionResolutionError` covers concrete failures, generic bound failures, sub/super conflicts, upper-bound universe conflicts, and normalization failures.
- `LexicalResolver` owns the solving algorithm over `RegionRelations`, `VarInfos`, and `RegionConstraintData`.

## Control flow

Resolution begins by asserting that equality constraints have already been decomposed into outlives constraints. Variables are initialized to `Empty` values tagged with their creation universes. The solver deduplicates constraints, normalizes their leak-check visibility away, and runs expansion. Expansion grows each variable from its lower bounds: `RegSubVar` and `VarSubVar` constraints push concrete values or universe-adjusted empty values upward until no tracked variable changes.

After expansion, `collect_errors` checks constraints with fixed upper bounds. Failed `RegSubReg` checks become `ConcreteFailure`; failed `VarSubReg` checks mark the variable as `ErrorValue` for later diagnostic collection. The same pass evaluates `VerifyBound` entries for generic and alias outlives obligations. Finally, `collect_var_errors` lazily builds `IndexedConstraintEdges` and walks incoming/outgoing bounds around errored variables to produce `SubSupConflict` or `UpperBoundUniverseConflict` diagnostics.

## Dependencies

This module depends on `RegionRelations` and `FreeRegionMap` for comparing free regions, `RegionConstraintData` for constraints and verifies, `IndexedConstraintEdges` for diagnostic graph traversal, and `test_type_match::extract_verify_if_eq` for conditional verification bounds. It also uses `TyCtxt`, region-kind variants, `IndexVec`, `FxHashSet`, and tracing.

## Integration points

`infer/outlives/mod.rs` invokes `resolve` after registered type-outlives obligations have been lowered. The resulting `LexicalRegionResolutions` are stored on `InferCtxt` and later used by full resolution to replace region variables. Error variants feed the compiler's region error reporting layer.

## Risks

The solver is conservative around placeholders and universes, often growing to `'static` when a variable cannot name a placeholder. This prevents invalid solutions but can create less precise errors. The algorithm relies on constraints being decomposed and on `VarInfos` matching variable indexes. Diagnostic quality depends on the graph walks finding representative lower/upper bounds without duplicate suppression hiding independent failures. Generic-bound verification is approximate for `IfEq` bounds and depends on late syntactic matching.

## Test/build signals

There are no local tests. Strong signals are rustc UI tests for lifetime errors, higher-ranked region errors, generic bound failures, `impl Trait` lifetime diagnostics, and debug builds that exercise assertions around undecomposed constraints and non-concrete regions.
