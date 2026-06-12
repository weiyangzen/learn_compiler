# Research: sources/rust/src/tools/rust-analyzer/crates/parser/Cargo.toml

## Purpose
This manifest defines the `parser` crate: rust-analyzer's Rust parser package. It declares package metadata, library settings, dependencies, features, and lint inheritance.

## Important APIs and data structures
There are no Rust APIs in this file. The important configuration surface is:
- Package name `parser`, version `0.0.0`, workspace metadata, and description.
- `[lib] doctest = false`.
- Runtime dependencies: `drop_bomb`, `ra-ap-rustc_lexer`, `rustc-literal-escaper`, `tracing`, `edition`, and `winnow` without default features.
- Dev dependencies: `expect-test` and workspace `stdx`.
- Features: empty default set and `in-rust-tree`.

## Control flow
Cargo uses this manifest to resolve and compile the parser crate. Feature selection controls whether rust-analyzer builds in normal or rust-tree contexts.

## Dependencies
The parser relies on rustc-compatible lexing, literal escaping, tracing, edition modeling, and `winnow` for frontmatter parsing. Test fixtures use `expect-test`.

## Integration points
The manifest integrates the parser crate into the rust-analyzer workspace and provides the external dependencies used by files such as `frontmatter.rs`, parser internals, and tests.

## Risks
Dependency version or feature changes can affect lexer compatibility, frontmatter parsing behavior, or build compatibility inside the Rust tree. Disabling doctests means examples in docs are not verified here.

## Test/build signals
Build signals are `cargo check` and parser crate tests. Inline grammar tests in source comments are extracted by `xtask`, so manifest dev dependencies must support that workflow.
