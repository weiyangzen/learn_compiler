# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/different_lifetimes.rs

## Purpose
This module reports lifetime mismatch diagnostics when both conflicting regions are anonymous/elided. It produces user-facing labels that explain which anonymous references or structs have different lifetimes and where data flows between them.

## Important APIs/Data Structures
`NiceRegionError::try_report_anon_anon_conflict` is the main reporter. It returns `Option<ErrorGuaranteed>` to indicate whether this specialized diagnostic was emitted.

`suggest_adding_lifetime_params` is a public helper used by borrow checking to attach the same lifetime-parameter suggestion machinery to an existing diagnostic.

The module uses `AnonymousParamInfo`, `find_anon_type`, `LifetimeMismatch`, `LifetimeMismatchLabels`, and `AddLifetimeParamsSuggestion`.

## Control Flow
`try_report_anon_anon_conflict` retrieves the error span and sub/sup regions. It rejects `ReferenceOutlivesReferent` concrete failures because this diagnostic would not make sense there.

It checks both regions with `tcx.is_suitable_region`, finds the anonymous HIR types containing each region, locates parameters carrying the regions, and determines whether either region appears in an anonymous return type.

If a return type is involved, it builds `LifetimeMismatchLabels::InRet`; otherwise it builds `LifetimeMismatchLabels::Normal`, including whether both regions came from the same HIR type. It then builds `AddLifetimeParamsSuggestion`, emits `LifetimeMismatch`, and returns the guaranteed error.

`suggest_adding_lifetime_params` constructs `AddLifetimeParamsSuggestion` with `add_note: false` and adds it to an existing `Diag`.

## Dependencies
The file depends on `rustc_errors`, `rustc_hir::Ty`, `rustc_hir::def_id::LocalDefId`, `rustc_middle::ty::{Region, TyCtxt}`, tracing, and local nice-region helpers. It also depends on `crate::errors` diagnostic/subdiagnostic structs and inference region error types.

## Integration Points
This is a specialized branch of the `nice_region_error` diagnostic system used by region inference and borrow checking. It integrates HIR type discovery (`find_anon_type`), parameter lookup (`find_param_with_region`), return-type detection (`is_return_type_anon`), and diagnostic emission through `tcx.dcx()`.

## Risks
The diagnostic depends on correctly identifying elided lifetimes and their source HIR types. Incorrect sub/sup association can point labels at the wrong parameter or return type. The code currently notes future extension to trait objects, so trait-object anonymous lifetime cases may fall through to other diagnostics.

## Test/Build Signals
Build signals require the `LifetimeMismatch` and `AddLifetimeParamsSuggestion` diagnostic definitions to match this module. Behavioral coverage is expected from UI tests for anonymous lifetime mismatch messages and borrow-check suggestions that call `suggest_adding_lifetime_params`.
