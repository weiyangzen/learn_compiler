# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_ty_lowering/dyn_trait.rs

## Purpose

`dyn_trait.rs` lowers HIR trait object types into `ty::Dynamic` values. It validates `dyn` syntax, expands trait aliases and supertraits, checks dyn compatibility, builds stable existential predicate lists, enforces required associated type/const bindings, computes object lifetime bounds, and provides focused diagnostics and suggestions for bare trait objects.

## Important APIs and Data Structures

- `lower_trait_object_ty` is the main entry point. It consumes object spans, HIR ids, poly trait refs, an object lifetime, and syntax kind, then returns a lowered dynamic type or an error type.
- `traits::expand_trait_aliases`, `traits::elaborate`, and `ClauseWithSupertraitSpan` provide expanded trait/projection bounds and span provenance through aliases and supertraits.
- `projection_bounds`, keyed by associated item `DefId` plus anonymized trait ref, deduplicate and conflict-check associated item bindings.
- `ordered_associated_items` records principal-trait and supertrait associated types/consts in stable definition order to avoid substitution-dependent existential predicate ordering.
- Diagnostic helpers include `prohibit_or_lint_bare_trait_object_ty`, `maybe_suggest_impl_trait`, `maybe_suggest_dyn_trait`, `maybe_suggest_add_generic_impl_trait`, `maybe_suggest_blanket_trait_impl`, `maybe_suggest_assoc_ty_bound`, and `maybe_suggest_typoed_method`.
- `replace_dummy_self_with_error` removes leaked `trait_object_dummy_self` from terms by replacing it with an error type.

## Control Flow

Lowering starts by rejecting or linting bare trait object syntax depending on edition. Each HIR trait ref is lowered using `trait_object_dummy_self` as `Self`, filtering predicates to the object self. Default traits are then added, trait aliases are expanded, elaborated `MetaSized` bounds may be stripped if they were not user-written, and bounds are split into regular and auto traits.

The object must have at least one trait and no more than one non-auto principal. User-written trait bounds are checked for dyn compatibility before associated projections are processed. Projection bounds from user syntax and trait aliases are stored by stable keys; conflicting bindings are diagnosed, and any binding term that mentions dummy `Self` is replaced with an error. The principal trait's supertraits are elaborated to collect associated items in a stable order and add inherited projection bounds when they do not mention `Self`.

The file then checks for required associated items that were not constrained, drops duplicate auto traits, erases dummy `Self` from the principal trait and projections, reports missing generic parameters caused by defaults mentioning `Self`, constructs sorted existential predicates, computes or infers the object lifetime, and finally returns `Ty::new_dynamic`.

Bare trait object diagnostics branch heavily by parent HIR context. Function returns prefer `impl Trait` and optionally `Box<dyn Trait>` suggestions; function parameters suggest generic parameters, `impl Trait`, or `dyn` depending on dyn compatibility; struct/enum fields may suggest adding a generic parameter; impl headers may suggest blanket impl forms.

## Dependencies

The file depends on `rustc_ast::TraitObjectSyntax`, HIR trait refs and parent nodes, lints for bare trait objects and unused associated type bounds, `rustc_middle::ty` existential predicates and folding, trait selection dyn-compatibility reporting and supertrait elaboration, `rustc_errors` diagnostics and suggestion plumbing, `SmallVec`, `FxIndexMap`, and `FxHashSet`. It also relies on sibling bound-lowering, associated item probing, lifetime lowering, and diagnostics methods from `HirTyLowerer`.

## Integration Points

This module is invoked when HIR type lowering sees a trait object type. It integrates with `bounds.rs` through `lower_poly_trait_ref`, default trait insertion, and associated item constraint lowering; with `errors.rs` for required associated item and multiple-principal diagnostics; with trait selection for dyn compatibility; and with lifetime lowering for object lifetime defaults. The existential predicate ordering directly affects type identity and downstream trait selection/codegen behavior.

## Risks

`trait_object_dummy_self` must never escape into final types or query-fed defaults; leakage can cause ICEs or unsound object predicates. Stable ordering of projections is critical because different substitutions must not create different `dyn Trait` predicate lists. Trait aliases and supertraits can produce duplicate or conflicting bindings and duplicate diagnostics. Suggestions for bare trait objects are context-sensitive and can be wrong if parent HIR assumptions, edition behavior, or dyn compatibility checks drift.

## Test and Build Signals

Key signals are UI tests for bare trait object errors/lints across editions, multiple non-auto traits in a trait object, empty trait objects, missing associated type/const bindings, conflicting projection bindings, unused associated type bound lints, object lifetime defaults, dyn-incompatible traits, trait aliases, supertrait projection elaboration, and dummy-`Self` leakage regressions. Build signals include passing `rustc_hir_analysis` and trait object/dyn compatibility suites.
