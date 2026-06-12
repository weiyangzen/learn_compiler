# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/Cargo.toml

## Purpose
Defines the standalone `ungrammar` crate metadata and confirms it has no runtime dependencies.

## Important APIs/data structures
The crate is version `1.16.1`, edition 2024, licensed MIT or Apache-2.0, and described as a DSL for concrete syntax trees.

## Control flow
Cargo builds only the library sources under `src/`; no features or dependency resolution paths are declared.

## Dependencies
There are no package dependencies. Workspace lint settings are inherited.

## Integration points
The crate is consumed by rust-analyzer xtask grammar generation and by the sibling `ungrammar2json` tool.

## Risks
Because there are no declared dependencies, all parsing behavior is in local handwritten code. Version compatibility matters for path users and published consumers.

## Test/build signals
`cargo test` builds the crate and runs the smoke parse test in `src/lib.rs`.
