# Research: sources/rust/compiler/rustc_codegen_ssa/src/target_features.rs

## Purpose
This file validates, expands, and exposes Rust target features for attributes, cfg evaluation, backend feature lists, inline assembly, retpoline flags, sanitizer flags, and compiler query providers.

## Important APIs/data structures
Key APIs include `from_target_feature_attr`, `check_target_feature_trait_unsafe`, `cfg_target_feature`, `check_tied_features`, `target_spec_to_backend_features`, `flag_to_backend_features`, `retpoline_features_by_flags`, `sanitizer_features_by_flags`, and `provide`. Internal helpers include `asm_target_features` and `parse_rust_feature_list`. It uses `TargetFeature`, `TargetFeatureKind`, `Stability`, `FxHashMap`, `FxHashSet`, `FxIndexSet`, `UnordMap`, and `UnordSet`.

## Control flow
Attribute parsing verifies each feature name, checks stability and ABI compatibility, expands implied features, and records whether features are enabled, forced, or implied. `parse_rust_feature_list` interprets `+feature` and `-feature`, skipping rustc-specific features and expanding both direct and inverse implications. `cfg_target_feature` combines base CPU features and `-Ctarget-feature`, validates unknown/forbidden/unstable features, checks tied feature consistency, and returns unstable and stable cfg-visible sets. Backend feature helpers translate target specs and flags into ordered enable/disable callbacks.

## Dependencies
The file depends on session configuration, target specs, feature stability metadata from `rustc_target`, HIR/codegen attributes, diagnostics from `crate::errors`, lint emission, symbols, edit-distance suggestions, and query provider registration.

## Integration points
It feeds `sess.target_features`, `sess.unstable_target_features`, the `rust_target_features`, `implied_target_features`, and `asm_target_features` queries. Codegen backends use the feature translation helpers to configure backend target machines. Attribute checking and inline asm validation consume the computed feature sets.

## Risks
Feature implication and inverse implication must remain consistent with target specs or cfg values diverge from backend behavior. ABI-required feature constraints can turn valid feature names into errors or lints. Rustdoc intentionally merges all target feature lists, which can mask target-specific stability differences. Tied feature handling reports only one offending group.

## Test/build signals
Relevant signals are UI tests for `#[target_feature]`, `cfg(target_feature)`, invalid feature suggestions, unstable/forbidden target features, ABI-incompatible features, AArch64 softfloat neon linting, retpoline feature emission, sanitizer feature emission, and backend target feature command-line tests.
