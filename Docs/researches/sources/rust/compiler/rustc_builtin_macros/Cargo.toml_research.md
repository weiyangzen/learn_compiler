# Research: sources/rust/compiler/rustc_builtin_macros/Cargo.toml

## Purpose

This manifest defines the `rustc_builtin_macros` crate, the compiler crate that implements built-in macro expansion support. It records package metadata, disables doctests for the library, declares internal compiler dependencies, and exposes the optional `llvm_enzyme` feature.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_builtin_macros"`, `version = "0.0.0"`, and `edition = "2024"`.
- Library setting: `doctest = false`.
- Internal path dependencies include AST, parsing, expansion, diagnostics, feature gates, HIR, indexing, lexer, lint definitions, proc macro support, session, span, and target crates.
- External dependencies include `smallvec`, `thin-vec`, and `tracing`.
- Feature declaration: `llvm_enzyme = []`.

## Control Flow

As a Cargo manifest, this file has no runtime control flow. Cargo uses it to resolve and compile the `rustc_builtin_macros` crate and its dependencies. The tidy alphabetical markers indicate dependency and feature ordering conventions enforced by project tooling.

## Dependencies

The dependency list shows that built-in macro expansion sits across the compiler front end and expansion layer. It consumes AST structures, pretty printing, attribute parsing, parser/lexer utilities, format parsing, diagnostics, feature/session state, lint definitions, target information, and proc-macro ABI support. `smallvec` enables compact stack-backed collections with `union` and `may_dangle`; `thin-vec` supports AST collection storage; `tracing` supports instrumentation.

## Integration Points

The crate is integrated into the compiler workspace through path dependencies under `compiler/`. Built-in macro implementations depend on this manifest to access expansion contexts, parser helpers, AST constructors, diagnostics, and target-specific assembly data. The `llvm_enzyme` feature is available for feature-gated built-in macro behavior elsewhere in the crate.

## Risks

The manifest does not show which dependency APIs are used by individual macro files, so source-level compatibility risks must be checked in Rust sources. Dependency additions should preserve tidy ordering. Version or feature changes to compact collection crates can affect AST allocation patterns, while internal path dependency changes can break macro expansion APIs.

## Test and Build Signals

Successful compiler builds and `cargo check` for `rustc_builtin_macros` validate these declarations. Doctests are intentionally disabled. There are no tests in this manifest; built-in macro behavior is covered by compiler UI and expansion tests.
