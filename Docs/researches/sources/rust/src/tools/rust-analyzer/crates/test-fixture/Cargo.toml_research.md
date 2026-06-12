# Research: sources/rust/src/tools/rust-analyzer/crates/test-fixture/Cargo.toml

## Purpose
Cargo manifest for the `test-fixture` crate, which provides high-level rust-analyzer fixture setup helpers.

## Important APIs/data structures
Defines package metadata, workspace-controlled edition/license/authors/rust-version/lints, empty default features, and `in-rust-tree`.

## Control flow
Cargo uses this manifest to build the fixture helper crate. The manifest itself has no runtime flow.

## Dependencies
Workspace dependencies include `hir-expand`, `test-utils`, `tt`, `cfg`, `base-db`, `span`, `stdx`, `intern`, `triomphe`, and `paths`.

## Integration points
The crate sits above `test-utils` and database crates to build realistic test databases from fixture strings.

## Risks
Dependency changes can affect many tests and compile time because fixture setup is broadly used.

## Test/build signals
Workspace cargo check/test validates the manifest; `in-rust-tree` supports rustc-private integration builds.
