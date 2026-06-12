# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/Cargo.toml

## Purpose
This manifest defines the `ide-db` crate, described as the core data structure representing IDE state for rust-analyzer. It declares package metadata, library behavior, dependencies, features, and lint inheritance.

## Important APIs/data structures
As a Cargo manifest, the important structures are the `[package]`, `[lib]`, `[dependencies]`, `[dev-dependencies]`, `[features]`, and `[lints]` tables. The package is named `ide-db`, has version `0.0.0`, disables doctests for the library, exposes default and `in-rust-tree` features, and inherits workspace metadata for repository, authors, edition, license, rust version, and lints.

## Control flow
Cargo reads this file to resolve and compile `ide-db`. The manifest first establishes package identity, then configures the library target, then declares third-party dependencies, local workspace dependencies, test dependencies, feature flags, and lints. There is no runtime control flow in the file.

## Dependencies
Third-party dependencies include `cov-mark`, `crossbeam-channel`, `tracing`, `rayon`, `fst`, `rustc-hash`, `either`, `itertools`, `arrayvec`, `memchr`, `salsa`, `salsa-macros`, `triomphe`, `nohash-hasher`, `bitflags`, and `smallvec`. Local dependencies include `base-db`, `parser`, `profile`, `stdx`, `syntax`, `span`, `vfs`, `hir`, `macros`, `test-utils`, `test-fixture`, and `line-index`. The manifest explicitly notes that `ide` should depend only on the top-level `hir` package, with subpackage APIs re-exported through `hir`.

## Integration points
The crate sits between IDE features and lower-level rust-analyzer infrastructure. Its dependencies show integration with incremental computation (`salsa`), syntax parsing, HIR, virtual files, spans, indexing, profiling, test fixtures, and concurrency/data-structure utilities.

## Risks
Changing dependencies can affect large parts of rust-analyzer because `ide-db` is a shared crate. Adding direct `hir-*` subpackage dependencies would violate the manifest comment's architectural boundary. Feature changes may affect in-tree builds, and disabling doctests means documentation examples are not validated here.

## Test/build signals
Cargo build/test of packages depending on `ide-db` is the main signal. Manifest-specific checks include dependency resolution, workspace lint application, and tests that require `expect-test` through `[dev-dependencies]`.
