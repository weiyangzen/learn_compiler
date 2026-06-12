# Research: sources/rust/src/tools/rust-analyzer/lib/la-arena/Cargo.toml

## Purpose
This manifest defines the `la-arena` crate, a small index-based arena without deletion used by rust-analyzer data structures.

## Important APIs/Data Structures
- Package metadata sets `name = "la-arena"`, version `0.3.1`, description, dual license, repository, documentation URL, categories, edition `2024`, and `rust-version = "1.85"`.
- The crate has no explicit dependencies in this manifest.
- `[lints] workspace = true` opts into workspace lint configuration.

## Control Flow
Cargo uses this manifest to compile the arena library from `src/lib.rs` and its internal `map.rs` module. The lack of dependencies keeps build resolution simple and makes the crate reusable as a low-level utility.

## Dependencies
The manifest depends on workspace lint settings and Cargo's Rust 2024 edition support. Runtime code only uses the Rust standard library in the listed source files.

## Integration Points
Other rust-analyzer crates can depend on `la-arena` for typed arena indices, dense storage, and sparse maps keyed by arena indices. Published metadata points documentation consumers to docs.rs and the rust-analyzer repository location.

## Risks
- The crate's public API is small and widely reusable; changes can ripple through many typed-index consumers.
- Raising `rust-version` or edition expectations affects downstream users.
- Because there are no feature flags, compatibility changes must be handled directly in the core API.

## Test/Build Signals
Useful signals are `cargo check -p la-arena`, `cargo test -p la-arena`, and doctests from examples embedded in `src/lib.rs`. Workspace lint checks should also pass.
