# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/region.rs

## Purpose

This file is the main region/lifetime error reporting implementation for trait selection inference. It receives `RegionResolutionError`s, tries nice region diagnostics first, filters and orders errors, then emits fallback diagnostics for concrete failures, placeholder failures, generic bound failures, sub/sup conflicts, and hidden opaque lifetime capture problems.

## Important APIs/data structures

- `TypeErrCtxt::report_region_errors` is the top-level entry point and returns `ErrorGuaranteed`.
- `process_errors` filters secondary generic-bound failures and sorts remaining errors by span.
- `note_region_origin` adds origin-specific notes for `SubregionOrigin`.
- `report_concrete_failure`, `report_placeholder_failure`, `report_generic_bound_failure`, `construct_generic_bound_failure`, `report_sub_sup_conflict`, and `report_inference_failure` are fallback diagnostic builders.
- `suggest_copy_trait_method_bounds` proposes copying trait method bounds into impl methods.
- `suggest_name_region`, `note_and_explain_region`, `explain_free_region`, `msg_span_from_named_region`, `emit_msg_span`, and `label_msg_span` support user-facing lifetime prose.
- `unexpected_hidden_region_diagnostic` and `suggest_precise_capturing` handle opaque type hidden-region diagnostics.

## Control flow

`report_region_errors` first returns an existing taint if inference is already tainted by errors. Otherwise it preprocesses errors, then for each error tries `try_report_nice_region_error`. If no nice diagnostic applies, it dispatches by `RegionResolutionError`: concrete failures become placeholder or concrete diagnostics, generic bound failures become bound diagnostics, sub/sup conflicts choose placeholder handling or sub/sup conflict handling, universe conflicts are reported as placeholder failures, and cannot-normalize errors become direct errors. `report_concrete_failure` then further dispatches by `SubregionOrigin`, building specific diagnostics and notes for subtype traces, reborrows, object bounds, parameter bounds, references outliving referents, impl item obligations, associated type bounds, user type ascriptions, and solver region constraints.

## Dependencies

The file depends on the nice-region module, `note_and_explain` structured notes, region constraint origins, `TypeError`, `RegionVariableOrigin`, HIR and type context queries, `ObligationCauseCode`, and many structured diagnostics from `crate::errors`. It also uses source spans and lifetime naming utilities from `rustc_span`.

## Integration points

This is the central integration point between the inferencer's region-resolution errors and the compiler diagnostic context. It calls into `nice_region_error`, `note_and_explain`, trait method bound copy suggestions, and opaque hidden lifetime capture suggestion helpers. Other inference diagnostics rely on its helper `note_and_explain_region` for consistent lifetime explanations.

## Risks

Because this file is a fallback hub, changes can alter many diagnostics. Filtering generic-bound failures improves quality but can hide secondary information if the primary error is misleading. Many branches rely on precise `SubregionOrigin` variants and span containment checks. There are also intentionally rough WIP diagnostics for solver region constraints. Hidden-region suggestions depend on opaque capture syntax and may need maintenance as precise capture rules evolve.

## Test/build signals

Broad UI coverage is required: concrete lifetime failures, placeholder failures, generic bounds, impl/trait method obligations, associated type bounds, reborrow/object-bound/reference-outlives errors, opaque hidden lifetime captures, and solver constraint diagnostics. Build signals include successful structured diagnostic construction and stable stderr ordering from span sorting.
