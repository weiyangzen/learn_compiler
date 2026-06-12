# Research: sources/rust/src/rustc-std-workspace/rustc-std-workspace-std/Cargo.toml

## Purpose
This manifest defines the `rustc-std-workspace-std` shim crate for integrating crates.io crates with the Rust standard library workspace.

## Important APIs/Data Structures
Package metadata sets name `rustc-std-workspace-std`, version `1.0.1`, edition `2021`, dual MIT/Apache-2.0 licensing, description, and repository.

## Control Flow
The manifest itself has no control flow. Cargo uses it to build the one-line library source.

## Dependencies
No explicit dependencies are declared. The library source reexports the built-in `std` crate.

## Integration Points
This shim gives workspace members a dependency target for standard-library APIs while preserving the standard library workspace's dependency model.

## Risks
Because the crate is a compatibility shim, its package name and reexport behavior are the key contract. Metadata drift can affect publishing or workspace resolution assumptions.

## Test/Build Signals
Cargo build resolution and successful compilation are the relevant signals. No local tests are configured.
