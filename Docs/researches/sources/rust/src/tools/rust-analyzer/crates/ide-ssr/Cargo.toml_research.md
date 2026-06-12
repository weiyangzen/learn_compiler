# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/Cargo.toml

## Purpose
This manifest defines the `ide-ssr` crate, rust-analyzer's structural search and replace library for Rust code. It declares crate metadata, dependencies, feature flags, and lint inheritance.

## Important APIs/data structures
The package is named `ide-ssr`, versioned `0.0.0`, and described as structural search and replace of Rust code for rust-analyzer. The library disables doctests. The only feature flags are empty `default` and `in-rust-tree`, the latter matching source files that conditionally enable `rustc_private`.

## Control flow
Cargo uses this file to compile the SSR implementation as a library crate. Normal builds compile with no default features beyond the empty default set. Builds inside the Rust tree can enable `in-rust-tree`.

## Dependencies
Runtime dependencies are `cov-mark`, workspace `itertools`, and local workspace crates `hir`, `ide-db`, `parser`, and `syntax`. Dev dependencies are `expect-test`, workspace `triomphe`, and local test crates `test-utils` and `test-fixture`. Lints are inherited from the workspace.

## Integration points
The manifest connects SSR to the rust-analyzer workspace dependency graph. The crate exports APIs from `src/lib.rs` that are used by IDE commands and assists. Test-only dependencies support fixture-driven SSR transformation tests and expectation snapshots.

## Risks
Changes to `hir`, `ide-db`, `parser`, or `syntax` APIs can break the crate because SSR deeply depends on semantic resolution, usage search, tokenization, and syntax trees. Disabling doctests means examples in comments are not checked by Cargo's doctest runner. The `in-rust-tree` feature must remain aligned with conditional `extern crate rustc_driver` use.

## Test/build signals
Primary signals are `cargo test -p ide-ssr` and workspace builds. Because lint config is workspace-owned, lint failures may surface when workspace lint rules change. The manifest itself has no executable tests but gates all SSR module compilation.
