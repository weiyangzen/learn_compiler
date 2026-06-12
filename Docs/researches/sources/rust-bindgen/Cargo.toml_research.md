# Research: sources/rust-bindgen/Cargo.toml

## Purpose
Defines the rust-bindgen Cargo workspace, shared package metadata, centralized dependency versions, workspace lint policy, release metadata, and dist profile.

## Important APIs/Data Structures
Workspace members include `bindgen`, `bindgen-cli`, `bindgen-integration`, `bindgen-tests`, quickchecking tests, and expectation tests. Shared dependencies include `bindgen`, `clang-sys`, `clap`, `prettyplease`, `syn`, `quote`, `regex`, `tempfile`, `cc`, `quickcheck`, and more. Workspace package settings set Rust 1.70.0 and edition 2021.

## Control Flow
Cargo loads this file to resolve the workspace with resolver 2, apply default members, inherit shared dependency versions into member manifests, enforce workspace lints, and provide release/dist metadata.

## Dependencies
Depends on Cargo's workspace/dependency inheritance semantics and downstream member manifests that reference `workspace = true`.

## Integration Points
This is the top-level coordination point for CI jobs, release tooling, member crates, and dependency upgrades across the listed bindgen subset.

## Risks
Centralized versions mean a dependency change affects multiple crates at once; MSRV changes must stay synchronized with README guidance; lint policy can turn newly introduced warnings into CI failures; release metadata defaults prevent accidental crate publishing unless member manifests opt in.

## Test/Build Signals
`cargo metadata`, `cargo check --workspace`, `cargo test --workspace`, `cargo clippy --workspace`, `cargo doc`, and cargo-release/cargo-dist commands all consume this manifest.
