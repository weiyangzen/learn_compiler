# Research: sources/rust/compiler/rustc_pattern_analysis/Cargo.toml

## Purpose
This manifest defines the `rustc_pattern_analysis` crate, which contains reusable pattern usefulness, exhaustiveness, and related match-analysis logic. It supports a default rustc-integrated build and optional feature-gated dependencies.

## Important APIs/data structures
The package is named `rustc_pattern_analysis`, version `0.0.0`, edition `2024`. Dependencies include always-on crates such as `rustc-hash`, `rustc_apfloat`, `rustc_index`, `smallvec`, and `tracing`, plus optional rustc-internal crates behind the `rustc` feature. Dev dependencies configure tracing subscribers for tests. The default feature set is `["rustc"]`.

## Control flow
Cargo uses this manifest to resolve dependencies and feature flags. With default features, the `rustc` feature enables optional compiler crates, `smallvec/may_dangle`, and `rustc_index/nightly`. With default features disabled, the crate can build a smaller non-rustc configuration as long as source-level `cfg` gates support it.

## Dependencies
The dependency list is tidy-alphabetized and mixes crates.io dependencies with path dependencies to sibling compiler crates. Optional dependencies include ABI, arena, data structures, diagnostics, HIR, macros, middle, session, and span crates.

## Integration points
The manifest is consumed by the Rust compiler workspace and by local crate tests in `rustc_pattern_analysis/tests`. Feature flags coordinate with source modules that have rustc-specific implementations, especially integration adapters and diagnostics.

## Risks
Changing default features can break rustc workspace builds or standalone test configurations. Optional dependency names must match `dep:` entries in the feature list. The `tidy-alphabetical-start/end` comments indicate rustc tidy checks may enforce ordering.

## Test/build signals
Build signals are `cargo check` or bootstrap checks for the crate with default features and, where supported, without default features. Test signals include exhaustiveness, intersection, and complexity tests under the crate's `tests` directory, plus tidy validation of dependency ordering.
