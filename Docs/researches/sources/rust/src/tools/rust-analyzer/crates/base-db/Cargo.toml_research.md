# Research: sources/rust/src/tools/rust-analyzer/crates/base-db/Cargo.toml

## Purpose
This manifest defines the `base-db` crate, which provides rust-analyzer's basic database traits and input structures. The concrete database implementation lives higher in the stack, while this crate owns shared salsa input contracts.

## Important APIs/Data Structures
Important manifest fields are package metadata inherited from the workspace, `doctest = false`, dependencies, features, and workspace lints. Features are `default = []` and `in-rust-tree = []`.

## Control Flow
Cargo resolves this crate through the root workspace. The crate compiles with local dependencies such as `cfg`, `syntax`, `vfs`, `span`, and `intern`, and uses external analysis infrastructure such as `salsa`, `dashmap`, `la-arena`, `triomphe`, and `rustc-hash`.

## Dependencies
Core dependencies support database storage (`salsa`, `salsa-macros`, `query-group`), concurrent maps (`dashmap`), compact arenas (`la-arena`), hashing (`rustc-hash`, `indexmap`), shared ownership (`triomphe`), version data (`semver`), tracing, cfg handling, syntax parsing, virtual files, spans, and interned symbols.

## Integration Points
Downstream crates depend on `base-db` for `SourceDatabase`, crate graph data, file text inputs, source roots, and target information. The `in-rust-tree` feature connects to rustc-private builds when used inside the Rust tree.

## Risks
Because this crate sits near the bottom of rust-analyzer's dependency graph, manifest changes can ripple widely. Feature changes must preserve downstream builds. Disabling doctests avoids doc-test execution but also means examples in docs are not independently checked.

## Test/Build Signals
`cargo check -p base-db` validates dependencies and feature wiring. Unit tests inside `src/input.rs` exercise crate graph behavior when running `cargo test -p base-db`.
