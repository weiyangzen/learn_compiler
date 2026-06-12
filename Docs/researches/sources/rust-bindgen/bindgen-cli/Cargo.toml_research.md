# Research: sources/rust-bindgen/bindgen-cli/Cargo.toml

## Purpose
Defines the publishable `bindgen-cli` crate and binary, including metadata, feature flags, and dependencies on the bindgen library.

## Important APIs/Data Structures
Declares binary `bindgen` at `main.rs`. Features include `logging`, `static`, `libcpp`, `runtime`, `prettyplease`, and internal libclang/testing feature selectors. Dependencies include `bindgen` with CLI/experimental/prettyplease features, optional `env_logger` and `log`, plus `proc-macro2` and `shlex`.

## Control Flow
Cargo uses this manifest to build the CLI package, inherit workspace Rust version/edition/lints, and enable default `logging` plus `runtime` behavior unless disabled.

## Dependencies
Depends on the workspace `bindgen` crate and feature forwarding to bindgen's static/runtime/libcpp/logging modes.

## Integration Points
This crate is a default workspace member, a release-enabled package, and a cargo-dist distributable CLI artifact.

## Risks
Feature forwarding must stay aligned with bindgen library feature names; publish metadata and shared versioning must stay synchronized with the workspace release flow; disabling default features changes libclang loading behavior.

## Test/Build Signals
`cargo build -p bindgen-cli`, `cargo run -- --help`, `cargo run -- --version`, and release packaging validate this manifest.
