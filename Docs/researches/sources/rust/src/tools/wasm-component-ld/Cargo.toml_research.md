# Research: sources/rust/src/tools/wasm-component-ld/Cargo.toml

Purpose

This manifest defines Rust's wrapper binary for `wasm-component-ld`. The wrapper lets the Rust repository manage and vendor the external linker tool as a Cargo dependency.

Important APIs/Data Structures

- Package name is `wasm-component-ld-wrapper`, version `0.1.0`, edition `2021`.
- `[[bin]]` exposes the binary name `wasm-component-ld` from `src/main.rs`.
- Dependency `wasm-component-ld = "0.5.22"` provides the actual implementation.

Control Flow

Cargo resolves the external implementation crate and builds the wrapper binary target. Runtime control is delegated by `src/main.rs`.

Dependencies

The sole declared dependency is the `wasm-component-ld` crate. The comment points readers to the directory README for tool behavior.

Integration Points

This package integrates an independently maintained Bytecode Alliance tool into the Rust tree while supporting vendored/offline builds and centralized version management.

Risks

The wrapper's behavior tracks the external crate version exactly. Updating `0.5.22` can change linker semantics without local source changes, so dependency bumps need validation.

Test/Build Signals

A successful build proves the wrapper binary target and dependency compile. Functional validation comes from invoking `wasm-component-ld` in relevant wasm component linking scenarios.
