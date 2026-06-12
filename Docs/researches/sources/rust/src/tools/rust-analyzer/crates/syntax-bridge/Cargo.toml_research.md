# Research: sources/rust/src/tools/rust-analyzer/crates/syntax-bridge/Cargo.toml

## Purpose
This manifest defines the `syntax-bridge` crate, whose description is conversions between syntax nodes and token trees for rust-analyzer.

## Important APIs/Data Structures
As a manifest, the key data is crate metadata and dependency wiring. The library disables doctests with `doctest = false`. The `in-rust-tree` feature forwards to `parser/in-rust-tree`, `tt/in-rust-tree`, and `syntax/in-rust-tree`.

## Control Flow
Cargo uses the manifest to resolve the crate graph, compile the library, and enable optional feature propagation. There is no executable control flow in the file.

## Dependencies
Workspace dependencies are `rustc-hash`, `syntax`, `parser`, `tt`, `stdx`, and `intern`. The `span` dependency is pinned as a path dependency with `default-features = false` because the comment notes that the workspace form does not work. Dev-dependencies are `expect-test` and workspace `test-utils`.

## Integration Points
The manifest places `syntax-bridge` between parser/syntax infrastructure and token-tree infrastructure. Its feature forwarding integrates it with rust-analyzer builds inside the Rust tree. Workspace lints are inherited through `[lints] workspace = true`.

## Risks
The path-specific `span` dependency is a sharp edge: changing it to a plain workspace dependency may break feature selection. Because the crate bridges low-level parser and token-tree crates, dependency version mismatches can surface as type or feature incompatibilities quickly.

## Test/Build Signals
Build signals are Cargo resolution and crate compilation. Test signals include dev-dependency-based tests in `syntax-bridge/src/tests.rs` and inline tests in `prettify_macro_expansion.rs`.
