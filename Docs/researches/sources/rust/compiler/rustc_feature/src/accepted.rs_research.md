# Research: sources/rust/compiler/rustc_feature/src/accepted.rs

## Purpose
This file declares language features that were once unstable and have since been stabilized. It preserves historical feature-gate metadata so rustc can recognize old gate names, report tracking issues, and maintain feature history without deleting entries.

## Important APIs and Data Structures
The `declare_features!` macro expands into `pub static ACCEPTED_LANG_FEATURES: &[Feature]`. Each entry records `(accepted, feature_name, stabilized_version, tracking_issue)`, converting optional tracking issues through `to_nonzero`. Entries use `rustc_span::sym` symbols and the shared `Feature` struct from `lib.rs`.

## Control Flow
There is no dynamic control flow beyond static initialization. At compile time, the macro turns the alphabetized list into a static slice. Runtime consumers iterate or search this slice, especially `find_lang_feature_issue` in `lib.rs` and feature-gate diagnostics that need stable-since data.

## Dependencies
The file depends on `rustc_span::sym` and `super::{Feature, to_nonzero}`. It also depends on tidy conventions: feature entries are grouped and alphabetized, and comments document that moving an unstable feature here should set the stabilization version.

## Integration Points
`ACCEPTED_LANG_FEATURES` is re-exported by `rustc_feature::lib` and searched alongside unstable and removed feature lists. It integrates with feature-gate parsing, diagnostics for stable feature attributes, and tooling such as tidy that parses the source directly.

## Risks
The largest risk is metadata drift: wrong stabilization versions, tracking issues, or ordering can produce bad diagnostics or tidy failures. Removing entries would violate the crate's historical feature tracking contract. The `"CURRENT_RUSTC_VERSION"` placeholder must be resolved appropriately during release workflows.

## Test/Build Signals
Signals include tidy's feature-list ordering checks, feature-gate UI tests for stabilized gates, and build failures if `sym` names or the shared `Feature` shape changes.
