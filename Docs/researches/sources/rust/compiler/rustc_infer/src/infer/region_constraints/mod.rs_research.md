# Research: sources/rust/compiler/rustc_infer/src/infer/region_constraints/mod.rs

## Purpose
This file owns the mutable collection of region inference constraints for `rustc_infer`. It records outlives/equality relationships, delayed verification obligations for non-variable regions and generic bounds, region LUB/GLB helper variables, and opportunistic region unification used before full region solving.

## Important APIs/Data Structures
`RegionConstraintStorage` stores variable origins, `RegionConstraintData`, LUB/GLB memo maps, a region unification table, and an `any_unifications` fast path flag. `RegionConstraintCollector` is the logged mutation facade used by `InferCtxtInner`. `ConstraintKind` and `Constraint` classify subregion/equality edges by whether each side is an inference variable. `Verify`, `GenericKind`, `VerifyBound`, and `VerifyIfEq` encode post-inference checks such as generic `T: 'a` obligations. `UndoLog` and `RegionSnapshot` connect the storage to inference snapshots.

## Control Flow
New region variables are allocated through `new_region_var`, which pushes origin metadata and creates a matching `RegionVidKey`. Relations flow through `make_subregion` and `make_eqregion`; those normalize trivial cases like `R <= 'static`, reject bound regions, add constraints, and in equality cases opportunistically unify variables or known universal regions. `lub_regions` and `glb_regions` reuse pairwise combination variables via `combine_vars`, which creates a fresh region and emits the defining outlives edges. `take_and_reset_data` drains constraints for NLL-style point-local analysis while retaining variables and resetting region unifications.

## Dependencies
The file depends on `rustc_data_structures` undo/unify storage, `rustc_index::IndexVec`, region/type definitions from `rustc_middle::ty`, `SubregionOrigin` and `RegionVariableOrigin` from the inference module, and `InferCtxtUndoLogs` for snapshot-aware rollback. The private `leak_check` submodule extends the collector with leak-check behavior.

## Integration Points
Type relations call `make_subregion`, `make_eqregion`, `lub_regions`, and `glb_regions` when comparing regions. Snapshot logic asks whether constraints were added since a marker. Region resolution consumes `RegionConstraintData`, while opportunistic region resolution folds equivalent `ReVar`s before final solving.

## Risks
Universe tracking must remain conservative: unifying two unknowns takes the smaller universe, while combination variables use the maximum universe of their inputs. Dropping or misclassifying constraints involving concrete regions can make later verification unsound. `take_and_reset_data` is illegal inside snapshots and must clear all relationship caches consistently.

## Test/Build Signals
Relevant signals are compiler type-checking, NLL borrow-checking, higher-ranked lifetime tests, leak-check tests, and snapshot rollback tests. No standalone tests live in this file; behavior is validated through the `rustc_infer` crate and UI suites that exercise region constraints.
