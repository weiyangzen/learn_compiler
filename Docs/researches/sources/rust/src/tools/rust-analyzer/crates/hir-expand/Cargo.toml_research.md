# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/Cargo.toml

## Purpose

This manifest defines the `hir-expand` crate, rust-analyzer's macro expansion layer. In this work item it matters because `hir-def` name resolution depends on `hir-expand` types for paths, names, macro IDs, proc macro kinds, token trees, source files, and expansion parsing.

## Important APIs and data structures

The manifest declares package metadata, disables doctests for the library, lists workspace-managed dependencies, and exposes the `in-rust-tree` feature. Important dependencies include `base-db`, `cfg`, `syntax`, `tt`, `mbe`, `span`, `parser`, `syntax-bridge`, `salsa`, `salsa-macros`, `query-group`, `intern`, `triomphe`, `smallvec`, `thin-vec`, and `expect-test` for dev tests.

## Control flow

Cargo uses this file to build `hir-expand` as a workspace crate. The feature `in-rust-tree` forwards to `syntax/in-rust-tree`. The dependency list establishes that macro expansion can parse syntax, handle token trees, query Salsa databases, intern names, evaluate cfg data, and bridge parser/syntax representations.

## Dependencies

External dependencies include `cov-mark`, `tracing`, `either`, `rustc-hash`, `itertools`, `smallvec`, `triomphe`, `query-group`, `salsa`, `salsa-macros`, and `thin-vec`. Local workspace dependencies include `stdx`, `intern`, `base-db`, `cfg`, `syntax`, `tt`, `mbe`, `span`, `parser`, and `syntax-bridge`.

## Integration points

The listed `hir-def` files import many `hir-expand` APIs: `ModPath`, `PathKind`, `Name`, `MacroDefId`, `MacroId` conversion helpers, `InFile`, `AstId`, file positions, proc macro kind mappings, and token trees. Any dependency or feature change here can affect name resolution, tests, and macro expansion.

## Risks

Because dependencies are workspace-managed, version or feature changes may alter macro expansion semantics across rust-analyzer. Disabling doctests means examples in this crate are not validated through doctest builds. The manifest itself has no Rust control flow, but build graph changes here can broaden rebuilds or break downstream crates such as `hir-def`.

## Test/build signals

Build signals are `cargo check -p hir-expand`, `cargo test -p hir-expand`, and downstream `hir-def` tests that use macro expansion. In this subset, `nameres/tests/macros.rs`, `proc_macro.rs`, `path_resolution.rs`, and `resolver.rs` are the most direct consumers.
