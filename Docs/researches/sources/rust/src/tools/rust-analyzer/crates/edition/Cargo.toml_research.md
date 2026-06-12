# Research: sources/rust/src/tools/rust-analyzer/crates/edition/Cargo.toml

## Purpose
This manifest defines the small `edition` crate, which shares Rust edition definitions between normal rust-analyzer code and code generation.

## Important APIs/Data Structures
The manifest inherits Rust version, edition, license, authors, and repository from the workspace. It has no declared dependencies and applies workspace lints.

## Control Flow
Cargo builds this crate as an independent library with only standard-library dependencies. Other workspace crates can depend on it when they need edition values without pulling in heavier analyzer crates.

## Dependencies
There are no package dependencies. The crate relies only on workspace metadata and lints.

## Integration Points
The corresponding `src/lib.rs` defines the `Edition` enum and parsing/display support. Its separation keeps edition definitions available to codegen and core code without creating cyclic dependencies.

## Risks
Because the crate is intentionally tiny, adding dependencies would increase coupling for all consumers. Version or edition metadata changes should remain aligned with the root workspace.

## Test/Build Signals
`cargo check -p edition` validates the manifest and source. There are no local tests in this manifest.
