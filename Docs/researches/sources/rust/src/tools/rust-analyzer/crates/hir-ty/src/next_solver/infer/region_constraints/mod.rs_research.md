# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/region_constraints/mod.rs

## Purpose

This file stores and collects lifetime/region constraints for the next trait solver inference context. It records region variables, outlives constraints, verification-only obligations, member constraints, and cached GLB/LUB combination variables, while integrating with the inference snapshot undo log.

## Important APIs and Data Structures

- `RegionConstraintStorage<'db>` owns variable metadata, `RegionConstraintData`, GLB/LUB maps, a region unification table, and an `any_unifications` flag.
- `RegionConstraintCollector<'db, '_>` is the mutation API used by inference to create region variables, add constraints, equate regions, combine regions, resolve region vars opportunistically, and snapshot/rollback region state.
- `RegionConstraintData<'db>` contains `constraints`, `member_constraints`, and `verifys`.
- `Constraint<'db>` distinguishes `VarSubVar`, `RegSubVar`, `VarSubReg`, and `RegSubReg` outlives forms.
- `Verify`, `GenericKind`, `VerifyBound`, and `VerifyIfEq` describe delayed region checks for generic values.
- `UndoLog<'db>`, `RegionSnapshot`, `CombineMapType`, and `TwoRegions` provide rollback and cached combination support.

## Control Flow

Region creation goes through `new_region_var`, which appends `RegionVariableInfo`, creates a matching `RegionVidKey` in the unification table, and records `AddVar`. Subregion constraints go through `make_subregion`, which rejects bound regions, ignores constraints ending at `'static`, and classifies the constraint by whether each side is a region variable. Equality goes through `make_eqregion`, which adds bidirectional subregion constraints and then attempts union-table unification for early opportunistic resolution.

GLB/LUB requests go through `glb_regions` and `lub_regions`. They short-circuit equal or static regions, otherwise use `combine_vars` to reuse or create a fresh region variable in the maximum universe of the operands and add the appropriate edges. `take_and_reset_data` drains accumulated constraint data outside snapshots and, if unifications happened, resets region unification roots back to unknown values derived from `var_infos`.

## Dependencies

The file depends on `ena` undo/unification tables, `rustc_type_ir` region and universe identifiers, `rustc_index::IndexVec`, `rustc_hash::FxHashMap`, the local next-solver `Region`, `Ty`, `AliasTy`, `Binder`, and `ParamTy` types, and the shared inference undo log from `snapshot::undo_log`.

## Integration Points

`InferCtxt` accesses this storage through `InferCtxtInner::unwrap_region_constraints()` and `RegionConstraintStorage::with_log`. The lattice relation creates region GLB/LUB variables through this collector. Snapshot/fudge logic queries `num_region_vars`, `vars_since_snapshot`, and `region_constraints_added_in_snapshot`. Region unification participates in the global `InferCtxtUndoLogs` through `UndoLog::RegionConstraintCollector` and `UndoLog::RegionUnificationTable`.

## Risks

The file relies on consistent parallel indexing between `var_infos` and the region unification table; mismatches would corrupt rollback or variable metadata. Region equality both emits constraints and unifies, so future changes must preserve NLL behavior in `take_and_reset_data`. The GLB/LUB cache key is ordered and does not canonicalize `(a, b)`, so callers must tolerate separate entries for reversed operands. Universe selection and `can_name` checks are soundness-sensitive because placeholders from newer universes must not leak into older variables.

## Test and Build Signals

Build signals include successful compilation of `hir-ty` with `ena`, `rustc_type_ir`, and tracing instrumentation. Behavioral signals include rollback restoring added variables, constraints, and combination map entries; equality producing both outlives edges and opportunistic common roots; `take_and_reset_data` leaving variables intact but draining relationships; and GLB/LUB region operations emitting the expected subregion directions.
