# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/snapshot/fudge.rs

## Purpose

This file implements inference "fudging": run a speculative inference operation in a snapshot, resolve the returned value, roll back the snapshot, and replace any now-rolled-back variables in the returned value with fresh variables that survive outside the snapshot.

## Important APIs and Data Structures

- `InferCtxt::fudge_inference_if_ok` runs a fallible closure inside `probe`, captures variables created during the snapshot, resolves the returned value, rolls back, and freshens snapshot-local variables.
- `InferCtxt::fudge_inference` applies the replacement folder when needed.
- `SnapshotVarData` records ranges and spans for region, type, int, float, and const variables created after a snapshot's initial `VariableLengths`.
- `InferenceFudger<'_, 'db>` implements `TypeFolder` and recreates snapshot-local variables.
- Helpers `vars_since_snapshot` and `const_vars_since_snapshot` compute ranges over unification tables.

## Control Flow

Before probing, `fudge_inference_if_ok` records current variable lengths. Inside the probe it runs the closure, builds `SnapshotVarData`, and resolves variables in the closure result as far as possible. The probe then rolls back all speculative state. Outside the probe, `fudge_inference` either returns the value unchanged if no new variables were created or folds it with `InferenceFudger`.

The fudger checks each infer type, region, or const variable against the captured ranges. Variables created during the snapshot are recreated with `next_ty_var`, `next_int_var`, `next_float_var`, `next_region_var`, or `next_const_var`, preserving stored spans where available. Variables from before the snapshot are left alone.

## Dependencies

The file depends on `ena` unification tables, `rustc_type_ir` inference variable IDs and folding traits, local `InferCtxt`, `UnificationTable`, `VariableLengths`, `Region`, `Ty`, `Const`, `ConstVariableValue`, and `ConstVidKey`.

## Integration Points

This is used by expected-type processing where speculative unification can improve coercion hints but must not commit the speculative bindings. It relies on snapshot/probe behavior from `snapshot/mod.rs`, variable length queries from all inference stores, and opportunistic resolution before rollback.

## Risks

The returned value can only safely preserve shape, not exact speculative identity. Spans for known const variables default to `Span::Dummy`, which can weaken diagnostics. If a new inference variable kind is added, `SnapshotVarData` and `InferenceFudger` must be extended or snapshot-local variables could leak. The function assumes resolved values that refer to snapshot-local variables can be soundly freshened.

## Test and Build Signals

Signals include expected-type coercion through constructors such as `Some(&[...])`, rollback leaving no committed speculative unifications, fresh variables replacing snapshot-local ones in returned values, and no panics from unexpected fresh inference variable variants.
