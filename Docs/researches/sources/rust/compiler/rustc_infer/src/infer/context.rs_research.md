# Research: sources/rust/compiler/rustc_infer/src/infer/context.rs

## Purpose

This file implements `rustc_type_ir::InferCtxtLike` for `rustc_infer::InferCtxt`, exposing inference operations to the librarified type layer and next trait solver infrastructure.

## Important APIs/Data Structures

The implementation maps associated `Interner` to `TyCtxt<'tcx>` and forwards APIs for solver mode, typing mode, universes, placeholder assumptions, region constraints, variable universes and roots, opportunistic resolution, fresh inference variables, binder instantiation, raw unification, variable instantiation, region constraints, type-outlives registration, and opaque type storage.

## Control Flow

Most methods are direct forwarding wrappers into existing `InferCtxt` methods or borrowed `inner` tables. Region-constraint overwrite and push operations record undo-log entries before mutating storage. `is_changed_arg` inspects generic args and unification tables to determine whether an argument has changed from an unresolved root variable.

## Dependencies

The file depends on `rustc_type_ir`, `rustc_middle` type and relation traits, `rustc_hir::def_id::DefId`, spans, error guarantees, undo logs, and inference internals such as `OpaqueTypeStorageEntries`, `RegionVariableOrigin`, and `SubregionOrigin`.

## Integration Points

This adapter lets generic type-system code operate against rustc's concrete inference context. It is central for next-solver code that expects the `InferCtxtLike` abstraction.

## Risks

Forwarded methods must preserve undo-log behavior for probes and snapshots. Borrowing `inner` mutably in many paths can expose runtime borrow conflicts if composed incorrectly. Region and opaque-type APIs must match solver expectations.

## Test/Build Signals

Signals include next-trait-solver tests, snapshot/probe rollback tests, opaque-type inference tests, and compile errors in the librarified type layer if trait method signatures drift.
