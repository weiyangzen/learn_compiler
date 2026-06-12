# Research: sources/rust/compiler/rustc_ast_pretty/Cargo.toml

## Purpose

This manifest defines the `rustc_ast_pretty` compiler crate. The crate provides pretty-printing infrastructure for Rust AST nodes and token streams, including the low-level pretty printer and the higher-level `pprust` interface.

## Important APIs/Data Structures

The manifest-level data includes:

- Package name: `rustc_ast_pretty`.
- Version: `0.0.0`.
- Edition: `2024`.
- Runtime dependencies: `itertools`, `rustc_ast`, `rustc_lexer`, and `rustc_span`.
- Dev dependency: `thin-vec`.
- Tidy alphabetical markers around both dependency sections.

## Control Flow

Cargo uses this manifest to build the pretty-printing crate. The crate root then exposes `pp` and `pprust`. There is no direct runtime flow in the manifest, but dependency availability controls what the pretty printer and tests can use.

## Dependencies

- `rustc_ast` supplies AST, token, and token-stream structures to print.
- `rustc_lexer` supports lexical/token rendering paths used by pretty-printing internals.
- `rustc_span` supplies symbols, spans, and formatting-relevant compiler types.
- `itertools` supports iterator formatting patterns.
- `thin-vec` is only needed for tests, as shown by its placement under `[dev-dependencies]`.

## Integration Points

`rustc_ast_pretty` is consumed by diagnostics and compiler tools that need source-like rendering of AST fragments. In this file set, `rustc_ast_passes/src/ast_validation.rs` depends on it to build suggestions for type alias where-clause movement and equality-constraint rewrites.

## Risks

Dependency changes can affect compiler layering. Because this crate is used by diagnostics, adding heavyweight or inappropriate dependencies would have broad build impact. Tidy alphabetical markers mean edits must preserve sorted order. Moving `thin-vec` from dev to normal dependencies would widen the runtime dependency graph.

## Test/Build Signals

Build signals include successful `cargo check` or bootstrap checking for `rustc_ast_pretty` and its consumers. Test signals include the crate's own pretty-printer tests under `pprust` and any compiler UI tests whose suggestions depend on stable pretty-printed output.
