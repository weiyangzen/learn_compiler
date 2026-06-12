# Research: sources/rust/compiler/rustc_feature/src/removed.rs

## Purpose
This file declares language feature gates that were removed instead of stabilized. It preserves metadata needed for diagnostics, historical tracking, and migration messages when users write obsolete `#![feature(...)]` attributes.

## Important APIs and Data Structures
`RemovedFeature` wraps a `Feature` plus an optional removal reason and optional pull request number. `opt_nonzero_u32!` builds optional `NonZeroU32` PR values. `declare_features!` expands the removed-feature list into `pub static REMOVED_LANG_FEATURES: &[RemovedFeature]`.

## Control Flow
The file has static macro expansion rather than runtime logic. Consumers search `REMOVED_LANG_FEATURES` by feature symbol, often through `find_lang_feature_issue` or feature-gate diagnostic code, then use `reason` and `pull` fields to explain removal.

## Dependencies
The file depends on `std::num::{NonZero, NonZeroU32}`, `rustc_span::sym`, and `super::{Feature, to_nonzero}`. It also depends on tidy's parsing and ordering expectations.

## Integration Points
`REMOVED_LANG_FEATURES` is re-exported by `lib.rs`. It integrates with feature-gate diagnostics and source tooling that maintains feature gate lifecycle records. Removed names remain part of compiler knowledge even when their implementation is gone.

## Risks
Bad reasons, issue numbers, or PR numbers reduce diagnostic quality. Some `since` values are explicitly inconsistent, so consumers must treat that field cautiously. Removing an entry would make obsolete gates look undeclared and could turn helpful removal diagnostics into confusing unknown-feature errors.

## Test/Build Signals
Signals include tidy ordering checks, feature-gate UI tests for removed features and removal messages, and build failures if symbol names or `Feature` fields drift.
