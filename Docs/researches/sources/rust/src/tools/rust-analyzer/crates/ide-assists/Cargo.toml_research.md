# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/Cargo.toml

## Purpose
This manifest defines the `ide-assists` crate, the rust-analyzer component that implements code assists and quick fixes. It establishes package metadata, disables doctests for the library, declares dependencies, and opts into workspace lint configuration.

## Important APIs/Data Structures
The important manifest entries are `[package]` metadata, `[lib] doctest = false`, `[dependencies]`, `[dev-dependencies]`, `[features]`, and `[lints]`. The only local feature is `in-rust-tree`, likely used when building rust-analyzer inside the Rust repository layout.

## Control Flow
Cargo reads this file to resolve and compile the crate. Normal builds compile runtime dependencies such as `syntax`, `ide-db`, `hir`, `stdx`, `cov-mark`, `itertools`, `either`, `smallvec`, and `tracing`. Test builds additionally compile `expect-test`, `test-utils`, and `test-fixture`.

## Dependencies
The crate depends on local workspace crates for syntax editing, IDE database services, HIR semantic queries, and utility helpers. External crates provide coverage marks, iterator utilities, sum types, small vectors, tracing instrumentation, and expectation-based tests.

## Integration Points
This manifest integrates `ide-assists` into the larger workspace via shared authors, edition, license, rust-version, repository, and lint settings. Local crate dependencies connect assist handlers to semantic analysis and source-change generation.

## Risks
Because versions and paths are workspace-driven, changes in workspace dependency versions can affect this crate without edits here. Disabling doctests means code examples in docs are not checked by Cargo doctest. Feature drift around `in-rust-tree` can create different behavior between standalone and Rust-tree builds if conditional code exists elsewhere.

## Test/Build Signals
`cargo test -p ide-assists` would use the dev-dependencies and embedded handler tests. `cargo check -p ide-assists` validates normal dependencies and workspace lint compatibility.
