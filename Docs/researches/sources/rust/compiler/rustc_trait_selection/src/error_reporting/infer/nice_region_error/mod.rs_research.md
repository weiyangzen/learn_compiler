# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/mod.rs

## Purpose

This file is the dispatcher and shared state container for "nice" region diagnostics. Nice region diagnostics are specialized lifetime error messages that try to replace a generic region-resolution failure with a more actionable message for common patterns such as named versus anonymous lifetime conflicts, placeholder mismatches, trait impl signature differences, and static `impl Trait` capture requirements.

## Important APIs/data structures

- `TypeErrCtxt::try_report_nice_region_error` constructs `NiceRegionError` and delegates to `try_report`.
- `NiceRegionError` stores the `TypeErrCtxt`, `generic_param_scope`, optional `RegionResolutionError`, and optional explicit `(Span, sub, sup)` tuple.
- `NiceRegionError::new` and `new_from_span` support construction from either a full region error or a precomputed span/region pair.
- `try_report_from_nll` limits the set of nice diagnostics used with MIR/NLL borrow checking.
- `try_report` orders all non-NLL nice diagnostic attempts.
- `regions` normalizes several region error forms into a `(span, sub, sup)` view.

## Control flow

The dispatcher first gives NLL diagnostics only the named-anonymous conflict and placeholder conflict/relation paths. The full `try_report` path emits from NLL-compatible diagnostics first, then tries impl-trait conformity, anonymous-anonymous conflict, static impl trait, and mismatched static lifetime in that order. Each reporter returns `None` when its pattern does not apply, so ordering determines which tailored diagnostic wins when multiple patterns could describe the same underlying region error.

## Dependencies

This module declares and connects the nice region submodules. It re-exports `suggest_adding_lifetime_params`, `find_anon_type`, `TraitObjectVisitor`, `HirTraitObjectVisitor`, `suggest_new_region_bound`, and `find_param_with_region`. It depends on `TypeErrCtxt`, `RegionResolutionError`, `TyCtxt`, `LocalDefId`, and `Span`.

## Integration points

`infer/region.rs` calls `TypeErrCtxt::try_report_nice_region_error` before falling back to generic region diagnostics. Other files in this directory implement methods on `NiceRegionError` and share the `tcx`, `generic_param_scope`, and `regions` helpers. The public re-exports allow nearby inference diagnostics to reuse anonymous-region and trait-object helper logic.

## Risks

Diagnostic quality depends heavily on dispatch order. Moving a reporter earlier can mask a more precise diagnostic; moving it later can make it unreachable. `regions` intentionally supports only concrete failures, sub/sup conflicts, and explicit span construction; other region error variants must be handled by reporters through `self.error` directly. The `generic_param_scope` field is central to recovering user-facing HIR spans, so passing the wrong scope will produce missed diagnostics or inaccurate suggestions.

## Test/build signals

Regression signals are UI tests whose stderr changes when a nice diagnostic stops firing or a fallback diagnostic appears. Build signals include all submodule method names matching the dispatcher calls and successful compilation of the re-exports used by sibling modules.
