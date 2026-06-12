# Research: sources/rust/compiler/rustc_ast_pretty/src/lib.rs

## Purpose

This crate root exposes Rust AST pretty-printing functionality. It enables the unstable language features required by the implementation and publishes the low-level pretty-printer module and the Rust-specific AST pretty-printer module.

## Important APIs/Data Structures

- Public module `pp` contains the Oppen/Mesa-style pretty-printing engine.
- Public module `pprust` contains Rust AST and token rendering APIs built on top of `pp`.
- Crate-level feature gates are `deref_patterns` and `negative_impls`; `negative_impls` is needed by the `BoxMarker` marker type in `pp.rs`.

## Control Flow

The file has no runtime control flow. It defines the compile-time crate feature environment and module graph. Consumers enter through `rustc_ast_pretty::pp` for low-level layout or `rustc_ast_pretty::pprust` for source-like Rust rendering.

## Dependencies

Dependencies are declared in `Cargo.toml`. This root depends on the module files `src/pp.rs` and `src/pprust/mod.rs` being present and valid under the enabled crate features.

## Integration Points

This crate is a utility layer used by diagnostics, macro-related rendering, tests, and other compiler components that need printable AST fragments. Keeping both modules public lets callers choose between direct pretty-printer control and higher-level AST-to-string helpers.

## Risks

Removing public modules would break many compiler callers. Removing crate-level features before implementation code is changed would break compilation. Adding new public modules here widens the crate API and should match a real compiler integration need.

## Test/Build Signals

The primary signal is successful compilation of `rustc_ast_pretty` and downstream crates. Pretty-printer behavior is checked through local tests in `pprust` and compiler UI tests that compare rendered suggestions or source output.
