# Research: sources/rust/src/tools/unstable-book-gen/Cargo.toml

Purpose

This manifest defines the `unstable-book-gen` tool crate, which generates stub pages and a summary for Rust's unstable book.

Important APIs/Data Structures

- Package metadata names the crate `unstable-book-gen`, version `0.1.0`, license `MIT OR Apache-2.0`, edition `2021`.
- `tidy = { path = "../tidy" }` supplies feature and unstable-book collection APIs.
- `num-traits = "0.2"` is included to unify feature selection with `rustbook` even though this crate does not directly need it.

Control Flow

Cargo uses the manifest to compile `src/main.rs` with the local tidy crate and the harmonized dependency set. Runtime behavior lives in the source file.

Dependencies

The important dependency is local `tidy`, tying this tool to the Rust repository layout. `num-traits` is a dependency-resolution integration detail with rustbook.

Integration Points

The tool participates in documentation generation for the unstable book and relies on tidy's understanding of compiler, library, env-var, and unstable-book paths.

Risks

Because `tidy` is a path dependency, this manifest is not standalone outside the Rust tree. The seemingly unused `num-traits` dependency can be tempting to remove, but the comment says it currently preserves feature unification with rustbook.

Test/Build Signals

A successful Cargo build validates the local tidy API compatibility and dependency graph. End-to-end correctness requires running the binary with library/compiler/src/destination paths.
