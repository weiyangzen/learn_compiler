# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_ty_lowering/mod.rs

## Purpose

This module lowers Rust type-system HIR into `rustc_middle::ty` forms. It covers HIR types, lifetimes, generic arguments, trait references, associated item paths, type-level constants, opaque types, trait objects, function pointer signatures, and several diagnostic-only recovery paths. It is the central abstraction behind the old `astconv` layer: callers supply a concrete `HirTyLowerer` implementation, while most lowering routines live on `dyn HirTyLowerer`.

## Important APIs and Data Structures

- `HirTyLowerer<'tcx>` is the core context trait. It provides `tcx`, diagnostics, current `item_def_id`, inference constructors (`re_infer`, `ty_infer`, `ct_infer`), trait-bound probing, associated item path lowering, function-signature lowering, ADT probing, type recording, optional `InferCtxt`, and dyn-compatibility checks.
- `GenericArgsLowerer<'a, 'tcx>` is the adapter consumed by `generics::lower_generic_args`; this file supplies a local `GenericArgsCtxt` for ordinary path segments.
- `PredicateFilter` controls which trait/bound clauses get emitted when lowering bounds: all predicates, only `Self` predicates, associated-type-defining traits, associated type bounds, or const-condition-only bounds.
- `RegionInferReason`, `ExplicitLateBound`, `IsMethodCall`, `GenericArgPosition`, and `OverlappingAsssocItemConstraints` carry lowering and diagnostic policy.
- `InherentAssocCandidate`, `ResolvedStructPath`, `GenericPathSegment`, `GenericArgCountMismatch`, and `GenericArgCountResult` are result and diagnostic carrier types for associated item selection, struct expressions, and generic argument checking.
- Internal helpers such as `LowerTypeRelativePathMode`, `PermitVariants`, `TypeRelativePath`, `AssocItemQSelf`, and `ForbidParamUsesFolder` model resolution modes and recovery constraints.

## Control Flow

Lowering starts from public methods such as `lower_ty`, `lower_lifetime`, `lower_const_arg`, `lower_impl_trait_ref`, `lower_poly_trait_ref`, `lower_fn_ty`, and path-specific helpers. `lower_ty` dispatches by `hir::TyKind`, recursively lowers child types and constants, records the lowered type for the HIR node, and constructs `Ty` variants such as slices, refs, tuples, function pointers, trait objects, paths, arrays, opaque types, type ascription inference variables, pattern types, and field-representing types.

Path lowering splits into resolved paths and type-relative paths. Resolved type paths handle nominal items, type aliases, opaque types, type parameters, `Self`, associated types, primitives, and variants where permitted. Type-relative paths first probe enum variants and inherent associated items, then resolve trait-associated items via `Self` aliases or type-parameter bounds. Associated item lowering validates accessibility, stability, ambiguity, generic arguments, and type-const eligibility.

Generic argument lowering checks counts, maps provided HIR lifetimes/types/consts to `ty::GenericArg`, applies defaults, creates inference placeholders when allowed, and emits error arguments for bad indices. Trait-ref lowering builds `ty::TraitRef` or `PolyTraitRef`, emits trait and host-effect clauses according to `PredicateFilter`, and lowers associated item constraints into extra predicates.

Const-argument lowering handles literal fast paths, anonymous constants, const params, tuple/array/struct/tuple-constructor forms, type-relative consts, function/constructor zero-sized values, and unevaluated constants. It feeds anon-const `type_of` where needed and rejects unsupported generic/lifetime/inference-heavy anon const contexts.

## Dependencies

The file depends heavily on `rustc_hir`, `rustc_middle::ty`, `rustc_infer`, `rustc_trait_selection`, `rustc_errors`, and `rustc_span`. Local dependencies include `check::check_abi`, `check_c_variadic_abi`, `NoVariantNamed`, `hir_ty_lowering::generics::{check_generic_arg_count, lower_generic_args}`, `hir_ty_lowering::bounds`, `dyn_trait`, `cmse`, and diagnostics in `crate::errors` and `hir_ty_lowering::errors`.

## Integration Points

Concrete implementations come mainly from collection/type-check contexts such as `collect::ItemCtxt`. Public wrappers in `lib.rs` call `ItemCtxt::lowerer().lower_ty_maybe_return_type_notation` and `lower_const_arg`. Other compiler phases consume the generated `Ty`, `Const`, `TraitRef`, predicates, and recorded HIR node types. The module also integrates with feature gates (`generic_const_args`, `inherent_associated_types`, `const_trait_impl`), stability checking, lint emission for ambiguous associated items, and diagnostic stashing for return type notation mistakes.

## Risks

The main risks are query cycles while probing type-parameter bounds, incorrect treatment of binders and late-bound variables, fragile inherent associated item resolution, generic const argument restrictions, and recovery paths producing ICE-prone inference or escaping-bound-variable results. Type-relative paths also contain intentionally incomplete support for arbitrary self types and inherent associated consts. Any change to generic argument ordering, trait-object lifetime defaults, or associated item constraint lowering can affect many later queries.

## Test and Build Signals

Useful signals are compiler UI tests around generic argument count errors, associated type/const paths, return type notation diagnostics, object lifetime defaults, min/generic const args, inherent associated types, field-of/type-pattern syntax, and function pointer late-bound lifetime errors. Build-time signals include successful `rustc_hir_analysis` compilation, no delayed bugs in path lowering, and stable query behavior for `type_of`, `predicates_of`, `explicit_predicates_of`, and `param_env`.
