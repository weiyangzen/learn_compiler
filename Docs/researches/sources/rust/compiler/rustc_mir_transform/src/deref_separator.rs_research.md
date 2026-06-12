# Research: sources/rust/compiler/rustc_mir_transform/src/deref_separator.rs

## Purpose

`deref_separator.rs` rewrites complex places so dereference chains are split into temporary assignments. This normalizes MIR places by ensuring later dereferences operate through temps and can carry deref-specific local metadata.

## Important APIs and Data Structures

- `Derefer` implements the required MIR pass.
- `deref_finder(tcx, body, add_deref_metadata)` is the reusable entry point.
- `DerefChecker` is a `MutVisitor` that edits places and accumulates `MirPatch` assignments.
- New locals can be created with `LocalInfo::DerefTemp` or `LocalInfo::Boring`.

## Control Flow

The visitor ignores empty projections, var-debug-info contexts, and places without a dereference after the first projection element. It finds the last dereference in the projection, walks projections, and for each dereference after some prior projection creates a temp of the current projected type. It inserts an assignment from the partially projected place to that temp, using `Rvalue::CopyForDeref` when deref metadata is requested. When the last dereference is reached, it rewrites the original place to start from the temp and retain the remaining projection. After visiting all basic blocks, the patch is applied.

## Dependencies

The file depends on MIR place/projection APIs, `MutVisitor`, `PlaceContext`, `TyCtxt`, `LocalDecls`, `LocalInfo`, `MirPatch`, and `ProjectionElem::Deref`.

## Integration Points

This pass is required and normalizes MIR before passes that assume dereferences are first or explicit. `elaborate_box_derefs.rs` explicitly relies on the invariant that derefs are first projections. `DataflowConstProp` treats `Rvalue::CopyForDeref` as invalid in runtime MIR, so pass ordering must remove or lower it before runtime MIR expectations.

## Risks

Incorrect projection slicing can change place semantics. The `add_deref_metadata` false path has a FIXME about whether retagging should occur, so reuse must be cautious. Skipping var debug info avoids changing debug-only places in this pass, but other passes may still need debug projection updates. Type computation for intermediate projections depends on `local_decls` matching the original body before patch application.

## Test and Build Signals

MIR tests should cover nested dereferences, field/index projections around derefs, debug info contexts, and metadata-tagged temps. Later box-deref elaboration tests should confirm the normalized first-deref shape. Build failures involving `CopyForDeref` in runtime MIR indicate pass-ordering or lowering issues.
