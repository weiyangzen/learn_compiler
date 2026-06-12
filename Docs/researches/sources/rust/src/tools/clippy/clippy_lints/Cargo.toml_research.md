# Research: sources/rust/src/tools/clippy/clippy_lints/Cargo.toml

## Purpose
This manifest defines the `clippy_lints` crate, the main crate containing Clippy lint implementations.

## Important APIs/Data Structures
The package is version `0.1.97`, edition `2024`, and carries normal package metadata. Dependencies include local crates `clippy_config`, `clippy_utils`, and `declare_clippy_lint`, plus crates used by lint implementations such as `arrayvec`, `cargo_metadata`, `itertools`, `quine-mc_cluskey`, `regex-syntax`, `serde`, `unicode-normalization`, `unicode-script`, `semver`, `url`, and `toml`.

## Control Flow
Cargo uses this manifest to compile the lint crate and expose rustc-private internals to rust-analyzer. The `toml` dependency preserves order to keep diagnostics stable.

## Dependencies
The manifest depends on sibling Clippy crates and selected third-party crates. `walkdir` is a dev-dependency.

## Integration Points
This crate is consumed by Clippy's driver and registration layers outside this file list. The `[lints.rust.unexpected_cfgs]` section allows the `bootstrap` cfg, and package metadata marks the crate as using `rustc_private`.

## Risks
Dependency changes affect many lint modules. Removing `preserve_order` from `toml` can destabilize diagnostic output. Version fields may be modified by release tooling.

## Test/Build Signals
The primary signal is successful compilation of `clippy_lints` with rustc-private access. Dependency or feature changes should also be checked against Clippy UI tests and metadata generation.
