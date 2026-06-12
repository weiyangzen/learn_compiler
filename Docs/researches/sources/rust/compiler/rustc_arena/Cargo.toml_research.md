# Research: sources/rust/compiler/rustc_arena/Cargo.toml

## Purpose

This manifest defines the `rustc_arena` crate. The crate implements arena allocation utilities used by the compiler: typed arenas for values requiring drop handling, dropless arenas for copy or non-dropping values, and a macro for declaring compiler arena structs.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_arena"`, `version = "0.0.0"`, and `edition = "2024"`.
- Dependency list: the only explicit dependency is `smallvec = "1.8.1"` with the `union` and `may_dangle` features enabled.

## Control Flow

As a Cargo manifest, this file has no runtime control flow. Its build-time role is to make the `smallvec` dependency available to `src/lib.rs`, where iterator allocation paths collect into `SmallVec<[T; 8]>` before moving values into arena storage.

## Dependencies

The manifest depends on `smallvec` and opts into features that matter for compact stack-backed buffers and compiler-style drop-check patterns. The crate source itself uses unstable Rust features, but those are declared in `src/lib.rs` rather than the manifest.

## Integration Points

Cargo uses this file to build `rustc_arena` as a standalone crate inside the compiler source tree. Other compiler crates can depend on `rustc_arena` and receive its arena allocation APIs. The dependency declaration supports both `TypedArena::try_alloc_from_iter` and `DroplessArena::try_alloc_from_iter`, which use `SmallVec` for reentrancy and panic-safety behavior.

## Risks

The manifest is intentionally minimal. Any source use of additional external crates would require this file to be updated. The `smallvec` feature selection is part of the crate's assumptions; removing `may_dangle` or `union` could affect compilation or behavior of the arena implementation and its drop-related patterns.

## Test and Build Signals

There are no manifest-local tests. Successful `cargo check` or `cargo test` for `rustc_arena` confirms the package metadata and dependency configuration are sufficient. Unit tests and benchmarks are defined in `src/tests.rs`, gated by the crate's test configuration and nightly-only test features.
