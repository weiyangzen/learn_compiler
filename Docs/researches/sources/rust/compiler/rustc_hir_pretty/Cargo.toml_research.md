# Research: sources/rust/compiler/rustc_hir_pretty/Cargo.toml

## Purpose

This manifest defines the `rustc_hir_pretty` crate, which pretty-prints HIR using AST pretty-printing infrastructure and HIR data types.

## Important APIs and Data Structures

The manifest declares package name `rustc_hir_pretty`, version `0.0.0`, and edition `2024`. It depends on `rustc_abi`, `rustc_ast`, `rustc_ast_pretty`, `rustc_hir`, and `rustc_span`.

## Control Flow

Cargo uses this file to resolve and build the pretty-printer crate. There is no runtime control flow here; the manifest controls compilation order and dependency availability.

## Dependencies

`rustc_ast_pretty` supplies the printer and comment infrastructure. `rustc_hir` supplies the HIR node model. `rustc_ast` supplies syntax utilities and shared AST representations needed for formatting tokens, attributes, ABIs, inline asm, and precedence. `rustc_abi` supplies ABI names, and `rustc_span` supplies spans, identifiers, symbols, and source maps.

## Integration Points

The crate is consumed by diagnostics and tooling that need source-like renderings of HIR nodes. The dependency block is within tidy alphabetical markers.

## Risks

Dropping `rustc_ast_pretty` or `rustc_hir` would break the core implementation. Adding heavy unrelated dependencies increases compiler crate coupling. Dependency ordering must remain tidy-compliant.

## Test/Build Signals

Signals include successful build of `rustc_hir_pretty`, tidy acceptance of the dependency block, and downstream diagnostics compiling where they call HIR pretty-printing helpers.
