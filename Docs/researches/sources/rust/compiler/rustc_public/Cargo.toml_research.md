# Research: sources/rust/compiler/rustc_public/Cargo.toml

## Purpose
This manifest defines the unstable `rustc_public` crate, a preview API exposing stable-MIR-style compiler information to tools.

## Important APIs/data structures
The crate metadata sets name `rustc_public`, version `0.1.0-preview`, and edition `2024`. Dependencies include internal compiler crates (`rustc_abi`, `rustc_hir`, `rustc_middle`, `rustc_public_bridge`, `rustc_session`, `rustc_span`, `rustc_target`), `scoped-tls`, `serde` with derive support, and `tracing`. `serde_json` is a dev dependency. The `rustc_internal` feature exposes unstable internal compiler APIs outside semver guarantees.

## Control flow
Cargo uses path dependencies to build against the in-tree compiler. Feature selection controls whether `src/rustc_internal` is compiled and exported.

## Dependencies
The manifest is tightly coupled to adjacent rustc crates and the bridge crate. `serde` supports serialization of stable IDs and data structures, while `scoped-tls` backs the compiler-interface context.

## Integration points
Other compiler crates and external tools consume this package as the public facade for stable MIR. The `rustc_internal` feature is the integration point for driver-based tools that need `TyCtxt` bridging.

## Risks
Because the crate is a preview unstable API, dependency changes can be broad. Accidentally enabling or relying on `rustc_internal` in stable-facing code would expose non-semver APIs. Path dependency drift can break the bridge if internal rustc types change without matching stable conversions.

## Test/build signals
`cargo check` or rustc bootstrap for this crate verifies path dependencies and feature gating. Unit tests use `serde_json`, so dev dependency resolution is also a build signal.
