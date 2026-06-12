# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/Cargo.toml

## Purpose
Defines the `smol_str` crate package metadata, feature surface, dependencies, benchmarks, and workspace lint integration.

## Important APIs/data structures
The crate is version `0.3.6`, edition 2024, with rust-version 1.89. Features include default `std`, optional `serde`, optional `borsh`, and optional `arbitrary`. The `bench` target uses Criterion with `harness = false`.

## Control flow
Cargo resolves default builds with `std`; enabling `serde` pulls `serde_core`, enabling `borsh` pulls `borsh`, and enabling `std` also enables std support for optional serde/borsh dependencies when present.

## Dependencies
Runtime optional dependencies are `serde_core`, `borsh`, and `arbitrary`. Dev dependencies include `proptest`, `serde_json`, `serde`, `criterion`, and `rand`.

## Integration points
Feature names gate modules in `src/lib.rs`, `src/serde.rs`, and `src/borsh.rs`. Docs.rs is configured to build all features with `docsrs` cfg. Workspace lints are inherited.

## Risks
The crate has a relatively new MSRV tied to Rust 1.89 and edition 2024. Optional serialization behavior must remain aligned with dependency feature forwarding, especially for `no_std` builds.

## Test/build signals
`cargo test` covers default std behavior; feature tests need `--features serde`, `--features borsh`, and no-default-feature builds. `cargo bench --bench bench` exercises the Criterion target.
