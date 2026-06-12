# Research: sources/rust/compiler/rustc_ast_lowering/src/delegation/generics.rs

## Purpose

This file implements the generic-parameter and generic-argument synthesis used while lowering delegation (`reuse`) declarations. Its job is to decide which generics from a delegation callee and its parent should be propagated into the lowered HIR, when user-provided arguments should suppress propagation, and how trait/free-function delegation cases handle implicit `Self`.

The implementation deliberately keeps generics in type-system form until HIR generics are actually needed. `HirOrTyGenerics` starts as `ty::GenericParamDef` data from `TyCtxt::generics_of`, then lazily uplifts to `hir::Generics` through `LoweringContext::uplift_delegation_generic_params`.

## Important APIs/data structures

- `DelegationGenericsKind` classifies propagation policy: `Default`, `UserSpecified`, `SelfAndUserSpecified`, and `TraitImpl(bool)`.
- `GenericsPosition` distinguishes parent generics, such as trait generics, from child generics, such as delegated method/function generics.
- `DelegationGenerics<T>` packages generics with their propagation kind and position.
- `HirOrTyGenerics<'hir>` stores either raw `ty::GenericParamDef` slices or uplifted `hir::Generics`.
- `GenericsGenerationResult` carries one generic group plus an optional `args_segment_id`.
- `GenericsGenerationResults` carries parent and child generation results, a possible `self_ty_id`, and `propagate_self_ty`.
- `GenericArgsPropagationDetails` reports whether arguments should be propagated and whether signature inheritance should consume user arguments.
- `LoweringContext::uplift_delegation_generics` is the main entry point.
- `HirOrTyGenerics::into_hir_generics`, `hir_generics_or_empty`, and `into_generic_args` form the lazy conversion and argument-generation API.
- `LoweringContext::create_generics_args_from_params` builds `hir::GenericArgs` from generated HIR params.

## Control flow

`uplift_delegation_generics` first determines the context containing the delegation through `tcx.def_kind(self.tcx.local_parent(self.owner.def_id))`. Trait impl delegations take a special path: parent generics are suppressed because signature inheritance will read trait-ref arguments from the impl header, while child generics are generated from the delegated signature parameters and tagged as `TraitImpl`.

For non-trait-impl contexts, the function detects whether the delegation is from a free context to a trait and whether implicit `Self` must be generated. It checks whether the penultimate path segment resolves to a trait or trait alias and can receive parent generics. User-provided generic arguments on the parent path segment suppress default propagation, except the free-to-trait method case may still synthesize `Self` via `SelfAndUserSpecified`. Child generic handling similarly depends on whether the final path segment has explicit args; explicit args preserve only the non-synthetic tail of signature parameters.

When downstream code asks for all generated params or predicates, `GenericsGenerationResults::all_params` and `all_predicates` call `into_hir_generics` on both parent and child results. Parameters are ordered with parent lifetimes, child lifetimes, then parent and child type/const params. Predicates are chained parent-first then child.

`uplift_delegation_generic_params` maps each `ty::GenericParamDefKind` to a HIR generic param, creates a fresh definition and HIR id, renames child `Self` params to `This`, and emits synthetic const-param types as `hir::TyKind::InferDelegation`. It also adds a lifetime self-outlives predicate like `'a: 'a` for every lifetime to force early-bound treatment.

`create_generics_args_from_params` converts generated params into HIR arguments, skipping `Self` and impl-trait params. Parent generic args include lifetimes; child generic args omit lifetimes unless the caller requested them.

## Dependencies

The file depends on AST delegation/path data from `rustc_ast`, HIR structures from `rustc_hir`, definition kinds and resolutions from `rustc_hir::def`, generic definitions from `rustc_middle::ty`, and symbols/spans from `rustc_span`. It uses `LoweringContext` APIs for fresh node ids, definition creation, HIR id lowering, arena allocation, and resolution lookup.

## Integration points

This module is an extension of `LoweringContext` and is consumed by delegation lowering code that needs generated generic params, where predicates, and propagated generic args for lowered delegation signatures/calls. It integrates with `TyCtxt::generics_of`, `TyCtxt::def_kind`, path segment argument presence, and resolver-derived path resolutions. The generated HIR params and args must be valid for later HIR analysis, especially predicate inheritance and generic ordering.

## Risks

- Incorrect propagation policy can silently alter delegation signatures, especially with user-specified generic args.
- Free-to-trait delegation has subtle `Self` behavior: generating, skipping, or renaming `Self` incorrectly can break trait method reuse.
- The lifetime predicate hack intentionally over-approximates early-bound lifetimes; changes here may affect later predicate folding.
- `into_generic_args` assumes HIR conversion already happened and ICEs through `bug!` otherwise.
- Const params use `InferDelegation::DefId`; downstream consumers must understand that placeholder.
- Generic ordering is duplicated here even though HIR analysis also orders generics, so changes may affect HIR stability and diagnostics.

## Test/build signals

Relevant validation should include compiler tests around delegation syntax, trait-to-free and free-to-trait reuse, trait impl reuse, explicit parent and child generic args, const generics in delegated signatures, lifetime propagation, and `Self` handling. Build signals include successful `rustc_ast_lowering` compilation and absence of HIR owner/id ICEs from generated params and predicates.
