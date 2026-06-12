# Research: sources/rust/compiler/rustc_passes/src/lib_features.rs

## Purpose
This file collects library feature declarations from stability attributes. Unlike language features, library features are declared throughout library code using `#[stable]`, `#[unstable]`, and const/body stability attributes.

## Important APIs/data structures
`LibFeatureCollector` stores `TyCtxt` and an accumulating `LibFeatures`. `extract` converts parsed stability attributes into `(feature, FeatureStability, Span)`. `collect_feature` maintains the feature stability map and emits duplicate or conflicting declaration errors. The provider is `lib_features`.

## Control flow
`lib_features` returns an empty set unless `staged_api` is enabled. Otherwise it constructs a collector and walks all HIR attributes with `tcx.hir_walk_attributes`. Each attribute visit calls `extract`; stable entries become `AcceptedSince`, unstable entries preserve optional old names, and invalid stable-since values are ignored because their parse errors are handled elsewhere. `collect_feature` accepts duplicate unstable declarations, rejects stable declarations with mismatched versions, and rejects stable/unstable conflicts.

## Dependencies
The file depends on parsed HIR attributes, `StabilityLevel`, `StableSince`, `LibFeatures`, `FeatureStability`, spans, symbols, and diagnostics in `errors.rs`.

## Integration points
`provide` installs `providers.lib_features`. Stability checking uses local and upstream `lib_features` to validate `#![feature(...)]` attributes, renamed features, stable feature lints, and implied feature relationships.

## Risks
The pass intentionally does no work without `staged_api`, so feature declarations in ordinary crates are invisible. Duplicate unstable declarations are allowed, which means later checks must tolerate multiple items sharing one unstable feature. Stable version equality is enforced, so inconsistent `since` spelling or placeholder handling can produce errors.

## Test/build signals
Tests should cover stable-twice mismatches, stable after unstable, unstable after stable, duplicate unstable declarations, const/body stability declarations, and disabled `staged_api`. Build signals include feature maps being available for `stability.rs` feature validation.
