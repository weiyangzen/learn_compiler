# Research: sources/rust/compiler/rustc_passes/src/stability.rs

## Purpose
This file implements API stability lookup, propagation, validation, and unstable API use checking. It also validates enabled library features, duplicate features, removed or renamed features, implied feature relationships, const stability, deprecation inheritance, and ineffective unstable impl annotations.

## Important APIs/data structures
`AnnotationKind` classifies where stability and deprecation annotations are required, prohibited, or container-only. Lookup providers include `lookup_deprecation_entry`, `lookup_stability`, `lookup_default_body_stability`, and `lookup_const_stability`. `stability_implications` maps `implied_by` relationships. `MissingStabilityAnnotations`, `Checker`, and `CheckTraitImplStable` are HIR visitors. `check_unused_or_stable_features` validates `#![feature]` usage against lang and lib feature sets.

## Control flow
Lookup functions read parsed HIR attributes and inherit from parents according to item kind, staged API mode, and `-Zforce-unstable-if-unmarked`. `check_mod_unstable_api_usage` runs `Checker` over a module to check paths, extern crates, trait impls, const trait usage, and unstable reexports. In staged API mode it also runs `MissingStabilityAnnotations`, which rejects incompatible annotations and missing stability on reachable APIs. On the top-level module, it calls `check_unused_or_stable_features`. Feature validation collects enabled lang/lib features, warns for stable or duplicate ones, removes features found in local and upstream `LibFeatures`, handles renamed and removed features, and errors on unknown or invalid implied features.

## Dependencies
The file depends on HIR attributes, feature tables from `rustc_feature`, `LibFeatures`, effective visibility, stability/deprecation types in `rustc_middle`, lint infrastructure, type/trait HIR visitors, and diagnostics from `errors.rs`.

## Integration points
`provide` registers stability lookup queries, implication queries, and module checking. Other compiler code calls `tcx.check_stability`, `tcx.lookup_stability`, and `tcx.lookup_const_stability`, backed by these providers. The file consumes `lib_features` collected by `lib_features.rs` and affects diagnostics throughout type checking and linting.

## Risks
Stability inheritance is subtle: fields, variants, constructors, default generic params, impls, trait impl items, and const functions all have different rules. `force_unstable_if_unmarked` changes behavior even without `staged_api`. Reexport handling deliberately allows unstable `use` items in some cases. Feature validation loads upstream feature data lazily for performance, so incorrect short-circuiting can hide unknown features or implied-feature errors.

## Test/build signals
UI tests should cover missing stability, deprecated-without-stability, stable-after-deprecated, const stability mismatch, stable feature lints, duplicate features, unknown/renamed/removed features, implied features, unstable reexports, const trait impl stability, and ineffective unstable impl lints. Bootstrap of staged API crates is the broadest build signal.
