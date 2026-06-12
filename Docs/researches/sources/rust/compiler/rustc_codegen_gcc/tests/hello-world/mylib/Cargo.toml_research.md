# Research: sources/rust/compiler/rustc_codegen_gcc/tests/hello-world/mylib/Cargo.toml

## Purpose

`mylib/Cargo.toml` declares the local library package used by the hello-world executable. It provides a minimal cross-crate dependency for Cargo smoke testing.

## Important APIs/Data Structures

The important data is Cargo metadata: package name/version/edition, dependency lock entries, workspace-local path dependencies, and any build configuration represented by the manifest or lockfile.

## Control Flow

Cargo reads the manifest or lockfile before invoking rustc. The file itself has declarative flow: package metadata selects sources, dependencies, and reproducible versions, then the surrounding `y cargo ...` wrapper chooses the GCC backend.

## Dependencies

It depends on Cargo's manifest or lockfile parser and on the adjacent test crate sources. The GCC backend is selected externally through rustc flags or the repository build wrapper rather than through this file alone.

## Integration Points

It integrates with `mylib/src/lib.rs` and the parent package's path dependency, exercising library compilation before the binary links against it.

## Risks

Risks include stale lockfile metadata, package names that no longer match nearby sources, or dependency declarations that accidentally bypass the intended GCC backend test path.

## Test/Build Signals

Build signals come from `cargo check`, `cargo build`, or `cargo run` for the adjacent test crate under the GCC backend wrapper. A stable lockfile is also a signal that dependency resolution is reproducible.
