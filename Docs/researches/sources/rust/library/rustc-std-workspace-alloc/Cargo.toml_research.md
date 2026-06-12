# Research: sources/rust/library/rustc-std-workspace-alloc/Cargo.toml

## Purpose
This manifest defines a small internal workspace shim crate used by the compiler build system to expose `alloc` under a package name that fits Cargo's dependency graph.

## Important APIs/Data Structures
The package is `rustc-std-workspace-alloc`, version `1.99.0`, edition 2024, with library path `lib.rs`. Tests, benches, and docs are disabled. It depends on the local `../alloc` crate.

## Control Flow
Cargo builds this shim as a regular library dependency, then `lib.rs` re-exports the real `alloc` crate.

## Dependencies
The only dependency is the standard-library `alloc` crate by path.

## Integration Points
Compiler-built crates can depend on this package to get `alloc` in the crate graph without conflicting with module names inside `alloc` itself.

## Risks
Because this is a build-system hack, changing package name, path, or disabled targets can affect bootstrap dependency resolution. It should not grow independent behavior.

## Test/Build Signals
Build success is the primary signal. There are no crate-local tests or docs to run.
