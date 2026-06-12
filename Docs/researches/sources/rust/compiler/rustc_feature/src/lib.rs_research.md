# Research: sources/rust/compiler/rustc_feature/src/lib.rs

## Purpose
This is the root of the `rustc_feature` crate. It defines shared feature metadata types, nightly/stable policy selection, feature issue lookup helpers, and the public re-export surface for accepted, removed, unstable, and built-in attribute feature data.

## Important APIs and Data Structures
`Feature` stores a `Symbol` name, version string, and optional tracking issue. `UnstableFeatures` models global policy as `Disallow`, `Allow`, or `Cheat`. `GateIssue` distinguishes language features from library features. Public helpers include `UnstableFeatures::from_environment`, `from_environment_value`, `is_nightly_build`, `find_feature_issue`, and private `find_lang_feature_issue` and `to_nonzero`.

## Control Flow
`UnstableFeatures::from_environment_value` checks `CFG_DISABLE_UNSTABLE_FEATURES` and `RUSTC_BOOTSTRAP`. Values `1` or a matching crate name enable `Cheat`; `-1` forces `Disallow`; otherwise staged builds disallow unstable features and non-staged builds allow them. `find_lang_feature_issue` searches unstable, accepted, and removed language feature tables and panics if the symbol is undeclared. The module then re-exports feature lists, enabled-feature types, attribute metadata, and compatibility/dependency tables.

## Dependencies
The file depends on local modules `accepted`, `builtin_attrs`, `removed`, `unstable`, optional `tests`, `std::num::NonZero`, and `rustc_span::Symbol`.

## Integration Points
Compiler session setup uses `UnstableFeatures` to decide whether unstable features are permitted. Feature-gate diagnostics use `find_feature_issue`. Many compiler crates import the re-exported `Features`, `UNSTABLE_LANG_FEATURES`, accepted/removed tables, built-in attribute maps, and cfg-gate helpers from this crate root.

## Risks
`RUSTC_BOOTSTRAP` handling is security- and release-policy-sensitive. A panic in `find_lang_feature_issue` means callers must only ask about declared language features. The `since` field is documented as inconsistent for removed features, so consumers must avoid overinterpreting it. Re-export changes can ripple widely across compiler crates.

## Test/Build Signals
The unit test in `src/tests.rs` covers `RUSTC_BOOTSTRAP` parsing. Broader signals are bootstrap builds on stable/beta/nightly configurations, feature-gate UI tests, and compile failures from downstream crates relying on this public surface.
