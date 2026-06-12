# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/context.rs

## Purpose
This file implements `rustc_type_ir::InferCtxtLike` for rust-analyzer's `InferCtxt`. It exposes inference operations, variable creation, region constraints, opaque type storage, and raw unification hooks to the librarified rustc type layer.

## Important APIs and Data Structures
- The `InferCtxtLike` implementation declares `DbInterner` as the interner and enables the next solver.
- Methods expose typing mode, universe creation, variable universes, opportunistic resolution, freshness, binder instantiation, raw unification, region relation, and opaque storage operations.
- `OpaqueTypeStorageEntries` is the associated storage-entry checkpoint type for opaque type snapshots.

## Control Flow
Most methods delegate directly into `InferCtxt` or its `inner` storage. Variable resolution probes unification tables and returns either known values or unresolved root variables. `is_changed_arg` determines whether a generic argument should be considered changed by checking lifetimes as stable and inspecting type/const inference variable state. Region relation methods register subregion or equality constraints. Opaque methods clone or mutate the inference context's opaque storage through undo-logged tables.

## Dependencies
The file depends on `rustc_type_ir::InferCtxtLike`, unification variable ids and values, `TypingMode`, relation traits, local next-solver types, `OpaqueHiddenType`, `OpaqueTypeStorageEntries`, and `BoundRegionConversionTime`.

## Integration Points
The rustc next trait solver calls through this trait to manipulate rust-analyzer inference state. This file is therefore a boundary layer between external solver logic and local data structures.

## Risks
Several methods are intentionally incomplete or simplified: `register_ty_outlives` is commented out, and `opaques_with_sub_unified_hidden_type` returns an empty vector with a FIXME. These gaps can limit opaque and outlives precision. Direct `borrow_mut` usage must avoid nested borrow conflicts. Raw unification hooks bypass higher-level diagnostics, so callers must satisfy invariants before using them.

## Test and Build Signals
Build errors will show trait API drift from `rustc_type_ir`. Behavioral tests should cover solver-driven unification, region constraints, opaque type registration/duplication, binder instantiation, and changed-argument checks used by stalled-goal reevaluation.
