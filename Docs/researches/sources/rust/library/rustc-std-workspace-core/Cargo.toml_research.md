# Research: sources/rust/library/rustc-std-workspace-core/Cargo.toml

## Purpose
This manifest defines the internal `rustc-std-workspace-core` shim crate used to expose `core` and force `compiler_builtins` into the compiler build graph.

## Important APIs/Data Structures
The package uses edition 2024 and enables Cargo's `public-dependency` feature. Its library is `lib.rs`, with tests, benches, and docs disabled. Dependencies are local `core` marked public and local `compiler_builtins` with the `compiler-builtins` feature.

## Control Flow
Cargo builds the shim and records the public dependency relationship for `core`. The Rust file then re-exports `core` and imports `compiler_builtins` for graph inclusion.

## Dependencies
It depends on `../core` and `../compiler-builtins/compiler-builtins`.

## Integration Points
This crate is consumed by compiler and standard-library workspace crates that need a Cargo-level stand-in for `core` plus compiler builtins.

## Risks
The dependency shape is build-system-sensitive. Removing `compiler_builtins` or public dependency metadata can change bootstrap crate graphs and linkage.

## Test/Build Signals
Successful bootstrap/Cargo build is the signal. There are no local tests, benches, or docs.
