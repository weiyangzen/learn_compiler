# Research: sources/rust/compiler/rustc_middle/src/ty/fast_reject.rs

## Purpose

This file reexports and specializes fast-rejection types from `rustc_type_ir` for `TyCtxt<'tcx>`. Fast rejection is used by trait selection and related matching code to cheaply rule out candidates by simplified type shape before doing expensive unification.

## Important APIs and Data Structures

- `pub use rustc_type_ir::fast_reject::*` exposes the generic fast-reject API from type-ir.
- `DeepRejectCtxt<'tcx, const INSTANTIATE_LHS_WITH_INFER, const INSTANTIATE_RHS_WITH_INFER>` aliases the type-ir deep rejection context with `TyCtxt<'tcx>` as the interner.
- `SimplifiedType` aliases `rustc_type_ir::fast_reject::SimplifiedType<DefId>`.

## Control Flow

There is no local algorithmic control flow in this file. All behavior is delegated to `rustc_type_ir::fast_reject`. The aliases ensure callers in `rustc_middle::ty` can refer to concrete rustc versions without repeating the interner and `DefId` parameters.

## Dependencies

The file depends on:

- `rustc_hir::def_id::DefId` for simplified ADT/trait identity.
- `rustc_type_ir::fast_reject` for the actual fast-rejection machinery.
- `super::TyCtxt` for the concrete interner parameter.

## Integration Points

`context/impl_interner.rs` uses `ty::fast_reject::simplify_type` and `SimplifiedType` when enumerating relevant impls for a self type. Trait selection and coherence code elsewhere can use these aliases to quickly discard impls whose simplified self type cannot match.

## Risks

- Since this is a thin alias module, the main risk is semantic drift in `rustc_type_ir::fast_reject` that changes behavior for all rustc callers.
- Incorrect const-generic parameters to `DeepRejectCtxt` at call sites can make matching either too conservative or too permissive.
- `SimplifiedType<DefId>` must match how trait impl maps are keyed; using another identity type would break lookups.

## Test and Build Signals

Relevant signals include trait selection, coherence, specialization, and performance tests that rely on impl candidate pruning. Build failures would typically indicate a changed type-ir API or associated type requirements.
