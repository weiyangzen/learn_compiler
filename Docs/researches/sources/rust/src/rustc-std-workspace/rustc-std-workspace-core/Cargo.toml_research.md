# Research: sources/rust/src/rustc-std-workspace/rustc-std-workspace-core/Cargo.toml

## Purpose
This manifest defines the `rustc-std-workspace-core` shim crate for standard-library workspace integration.

## Important APIs/Data Structures
Package metadata sets name `rustc-std-workspace-core`, version `1.0.1`, edition `2021`, dual MIT/Apache-2.0 license, and repository metadata.

## Control Flow
The manifest has no runtime control flow. Cargo uses it to compile the associated library.

## Dependencies
No dependencies are declared. The library reexports Rust's built-in `core` crate.

## Integration Points
This crate gives crates.io crates vendored into or built with the standard library workspace a predictable dependency name for `core`.

## Risks
Name, version, or edition changes could affect consumers pinned to the shim identity. The lack of dependencies is intentional and should remain minimal.

## Test/Build Signals
Cargo resolution and compilation of the workspace crate are the relevant signals; no tests are declared here.
