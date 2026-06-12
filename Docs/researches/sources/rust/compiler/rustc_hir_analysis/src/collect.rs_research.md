# Research: sources/rust/compiler/rustc_hir_analysis/src/collect.rs

## Purpose

This file is the top-level collection module for `rustc_hir_analysis`. Collection computes item-level, interprocedural facts such as `type_of`, `generics_of`, `predicates_of`, `adt_def`, `trait_def`, `fn_sig`, impl headers, opaque origins, const defaults, and anon-const classification. It deliberately avoids function body type checking except for targeted recovery paths such as inferred return type diagnostics.

The module also wires collection queries into `rustc_middle::query::Providers`, defines the item-signature lowering context, and owns common diagnostics and helper logic used by submodules under `collect/`.

## Important APIs and Data Structures

- `provide(providers: &mut Providers)` installs query providers from this file and submodules: `type_of`, `item_bounds`, `generics_of`, `predicates_of`, trait/ADT/function signature queries, impl trait headers, coroutine metadata, opaque metadata, const defaults, anon const kind, and type const item values.
- `ItemCtxt<'tcx>` is the item-level HIR-to-ty lowering context. It stores `TyCtxt`, the current `LocalDefId`, and a taint cell for delayed/lowered errors. It implements `HirTyLowerer` without an inference context.
- `HirPlaceholderCollector` visits HIR types and records `_` placeholder spans, tracking whether any placeholder may be const inference.
- `placeholder_type_error_diag` and `bad_placeholder` centralize diagnostics for placeholders in item signatures.
- ADT helpers include `lower_variant_ctor`, `lower_enum_variant_types`, `NestedSpan`, `FieldDeclSpan`, `FieldUniquenessCheckContext`, `lower_variant`, and `adt_def`.
- Trait and impl APIs include `trait_def`, `impl_trait_header`, `check_impl_constness`, and `polarity_of_impl`.
- Function signature APIs include `fn_sig`, `lower_fn_sig_recovering_infer_ret_ty`, `recover_infer_ret_ty`, `late_param_regions_to_bound`, `suggest_impl_trait`, and `compute_sig_of_foreign_fn_decl`.
- Metadata queries include `coroutine_kind`, `coroutine_for_closure`, `opaque_ty_origin`, `rendered_precise_capturing_args`, `const_param_default`, `anon_const_kind`, and `const_of_item`.

## Control Flow

Collection starts through the query provider table. Query calls then dispatch into either this file or one of the `collect/*` submodules.

`ItemCtxt` is used whenever HIR item signatures must be lowered to `ty` representations. Its `HirTyLowerer` implementation reports illegal inference placeholders, lowers function signatures, resolves associated item paths, probes parameter bounds through `type_param_predicates`, screens inherent associated type candidates, and returns no `InferCtxt` because item collection is not body inference.

ADT collection lowers the HIR item into a `ty::AdtDef`. For enums, `adt_def` records explicit or relative discriminants and calls `lower_variant`; `lower_enum_variant_types` later evaluates discriminants, detects overflow, checks `repr(C)` portability lints, and forces field/ctor `generics_of`, `type_of`, and `predicates_of` queries.

Function signature collection branches by HIR node kind. Free functions and provided/default impl methods can recover inferred return types by consulting typeck results and emitting replacement suggestions. Required trait methods, trait impl methods, foreign functions, and tuple constructors are lowered directly. Closure signatures are intentionally rejected through `bug!` because callers must use closure args.

Impl collection lowers the self type and trait ref into an `ImplTraitHeader`, checks invalid `const impl` combinations, applies reservation/negative polarity rules, and preserves trait safety and constness.

Anon const classification follows the HIR parent shape and feature gates. It distinguishes generic const expressions, generic const args, min generic const args, repeat expression counts, and non-type-system anon consts. The generic const args path checks whether the anon const is exactly the RHS of a const item and whether it uses generic parameters.

## Dependencies

This file depends heavily on:

- `rustc_hir` node shapes, visitors, attributes, generics, function signatures, opaque origins, and const item forms.
- `rustc_middle::ty` for `TyCtxt`, `Ty`, `Const`, `AdtDef`, `TraitDef`, `ImplTraitHeader`, binders, regions, generics, signatures, discriminants, and anon const kinds.
- `crate::hir_ty_lowering::{HirTyLowerer, RegionInferReason, InherentAssocCandidate}` for lowering HIR signatures and bounds.
- `rustc_infer` and `rustc_trait_selection` only in limited places, mainly diagnostics/suggestions and trait implementation probing for inferred return type suggestions.
- `rustc_errors`, `crate::errors`, spans, symbols, lints, and attributes for user-facing diagnostics and internal delayed bugs.

## Integration Points

- This is the module-level provider registrar consumed by the compiler query system.
- Submodules `generics_of`, `item_bounds`, `predicates_of`, `resolve_bound_vars`, and `type_of` are linked through `provide`.
- `ItemCtxt` is the shared lowering context used by this file and the bounds/predicates submodules.
- Query outputs feed later type checking, trait solving, coherence, layout, vtable construction, diagnostics, and const evaluation.
- `type_param_predicates` from `predicates_of.rs` is called by `ItemCtxt::probe_ty_param_bounds`.
- `tcx.ensure_ok()` calls force dependent collection queries while preserving error-aware query behavior.

## Risks

- `ItemCtxt` deliberately has no inference context; any path that accidentally requires body inference or normalization under a specific param environment can produce wrong assumptions or cycles.
- Placeholder recovery and inferred return type recovery consult typeck and try to emit suggestable types. Leaking unnameable types into item signatures is explicitly guarded but remains a sensitive diagnostic path.
- Associated item path lowering with late-bound regions has complex suggestions and context-specific behavior for fields, variants, items, and impl/trait items.
- ADT discriminant and `repr(C)` logic depends on target integer widths and signed extension; mistakes can affect portability diagnostics or enum layout assumptions.
- Anon const kind classification is feature-gated and parent-shape-sensitive, so changes in HIR lowering or generic const feature behavior can break generics inheritance and const evaluation.
- Several unexpected HIR shapes use `bug!` or `span_bug!`, making query preconditions important.

## Test/Build Signals

- UI tests around item signature placeholders, `_` return type recovery, `impl Trait` suggestions, associated item generic parameter suggestions, and trait object lifetime elision should exercise `ItemCtxt` diagnostics.
- ADT tests for duplicate fields, enum discriminant overflow, and `repr(C)` enum lints signal `adt_def` and `lower_enum_variant_types` behavior.
- Tests involving const trait impls, negative/reservation impls, trait attributes, auto traits, marker traits, and specialization attributes signal `trait_def` and `impl_trait_header`.
- Generic const expression and generic const arg tests signal `anon_const_kind`, `const_param_default`, and `const_of_item`.
- Rustc query build failures, ICEs in `fn_sig`, or changed UI output are strong signals because this file provides central collection queries.
