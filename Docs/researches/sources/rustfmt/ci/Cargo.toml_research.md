# Research: sources/rustfmt/ci/Cargo.toml

## Purpose
Defines the `ci-integration` helper crate used to run rustfmt CI workflows.

## Important APIs/data structures
The manifest declares package name `ci-integration`, version `0.0.1`, edition `2024`, `publish = false`, and an empty workspace table.

## Control flow
No runtime control flow exists in the manifest. Cargo uses it to compile `ci/src/main.rs` as the crate entry point.

## Dependencies
No external dependencies are declared; all CI helper code uses the Rust standard library.

## Integration points
Paired with `ci/Cargo.lock` and the `ci/src` command modules. It can be built and run independently from the main rustfmt package.

## Risks
Edition 2024 requires a sufficiently new Rust toolchain. The empty workspace table keeps this crate isolated, which is intentional but can surprise tooling expecting inheritance from the parent workspace.

## Test/build signals
`cargo build --locked` in this directory is the primary manifest validation signal.
