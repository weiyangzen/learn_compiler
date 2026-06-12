# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/static_impl_trait.rs

## Purpose

This file reports and suggests fixes for lifetime errors where an `impl Trait` or `dyn Trait` return position effectively requires captured data to satisfy a `'static` bound. It also provides helper visitors for detecting implicit object lifetime defaults in impl self types.

## Important APIs/data structures

- `NiceRegionError::try_report_static_impl_trait` recognizes a `SubSupConflict` whose subregion is `'static`.
- `suggest_new_region_bound` adds suggestions to return-position `impl Trait` and `dyn Trait` HIR types.
- `make_elided_region_spans_suggs` prepares multipart suggestions for making elided input lifetimes explicit.
- `NiceRegionError::get_impl_ident_and_self_ty_from_trait` maps an impl or trait item to the relevant impl self type.
- `TraitObjectVisitor` collects dynamic trait objects with static object lifetimes from lowered types.
- `HirTraitObjectVisitor` maps those trait object definitions back to HIR trait object spans with implicit object lifetime defaults.

## Control flow

`try_report_static_impl_trait` starts from a sub/sup conflict where `'static` is the required subregion, finds the suitable anonymous super region, then finds the parameter carrying that region. It computes whether to mention the parameter as the influencer, deduplicates captured spans, decides whether the requirement span should be a label or a note, and creates a `ButNeedsToSatisfy` diagnostic. It then asks `return_type_impl_or_dyn_traits` for return types in the relevant function and calls `suggest_new_region_bound` to propose adding a bound such as `+ '_`, replacing an explicit `'static`, or making input elided lifetimes explicit when multiple elided lifetimes require a named parameter.

## Dependencies

The file depends on HIR type forms (`OpaqueDef`, `TraitObject`, lifetime kinds, generic params), type visitation, `FxIndexSet`, `TyCtxt` HIR queries, and structured diagnostics. It also relies on `find_param_with_region` through `NiceRegionError` utilities.

## Integration points

`mod.rs` re-exports `TraitObjectVisitor`, `HirTraitObjectVisitor`, and `suggest_new_region_bound`, and calls `try_report_static_impl_trait` in the full nice-region path. `mismatched_static_lifetime.rs` uses the trait object visitors to explain implicit static lifetimes on impl self types. The suggestion helper is reusable by diagnostics that already know the return types, lifetime name, and captured parameter.

## Risks

Suggestion correctness depends on HIR span quality and on distinguishing async desugaring from user-written `impl Trait`. The file contains FIXME notes around precise captures and parenthesized `dyn Trait` cases, so newer return-position capture syntax can require updates. The multi-elided-lifetime suggestion chooses an existing named lifetime or introduces `'a`; conflicts with user style or existing names are possible if surrounding generics are unusual.

## Test/build signals

Tests should cover return-position `impl Trait`, `dyn Trait` implicit object lifetime defaults, explicit `'static` replacement, multiple elided input lifetimes, async functions, trait methods, and impl self type trait objects. Build signals include structured suggestions remaining valid and visitor traversal compiling against current HIR lifetime and generic parameter forms.
