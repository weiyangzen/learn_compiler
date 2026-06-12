# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/mismatched_static_lifetime.rs

## Purpose

This file reports a tailored diagnostic when trait selection chooses an impl whose lifetime requirements effectively introduce a `'static` requirement that the original where-clause cannot satisfy. It turns a concrete region failure into an explanation that points at the unmet lifetime requirement, the selected impl, and any implicit object lifetime defaults inside that impl.

## Important APIs/data structures

- `NiceRegionError::try_report_mismatched_static_lifetime` is the only entry point.
- It matches `RegionResolutionError::ConcreteFailure` where the subregion is `'static`.
- It requires `SubregionOrigin::Subtype(TypeTrace { cause, .. })` and an `ObligationCauseCode::MatchImpl(parent, impl_def_id)` rooted in a `WhereClause` or `WhereClauseInExpr`.
- It builds diagnostics from `MismatchedStaticLifetime`, `IntroducesStaticBecauseUnmetLifetimeReq`, `DoesNotOutliveStaticFromImpl`, and `ImplicitStaticLifetimeSubdiag`.
- It uses `RegionExplanation::new` from `note_and_explain` to explain the non-static region.

## Control flow

The function exits early unless the region error has the exact shape of a concrete subtype failure caused by impl matching. It extracts the where-clause span from the parent obligation, rejects dummy spans, then prepares a multispan note explaining that the where-clause introduced an unmet lifetime requirement. If the impl is local, it inspects the HIR impl self type and the type of the impl. `TraitObjectVisitor` finds dynamic trait object principal `DefId`s with static object lifetimes, and `HirTraitObjectVisitor` maps those back to HIR spans with implicit object lifetime defaults. If such spans exist, the diagnostic includes notes and suggestions at those implicit locations; otherwise it points at the impl definition span. Non-local impls are represented by the impl definition span only.

## Dependencies

The file depends on the `nice_region_error::static_impl_trait` visitors, HIR item lookup, type visitation, obligation cause codes, and the structured diagnostic definitions in `crate::errors`. It also depends on `note_and_explain` for region prose.

## Integration points

`try_report` in `nice_region_error/mod.rs` invokes this reporter after the static impl trait reporter. The code specifically complements impl-matching diagnostics by stripping away the extra "points at argument expression" obligation and focusing on the original where-clause.

## Risks

The pattern match is intentionally narrow. Small changes to obligation cause wrapping can cause this nice diagnostic to stop firing. Local impl analysis uses trait-object discovery as a heuristic; if multiple impls or nested object types map ambiguously, suggestions may be incomplete. The code also comments that it should point at the lifetime more precisely, so span quality is a known limitation.

## Test/build signals

Relevant tests should cover where-clauses that select impls with implicit `'static` trait object bounds, local and non-local impls, dummy spans, and cases where the selected impl does not contain an implicit object lifetime. Build signals are stable structured diagnostic construction and unchanged region explanation output.
