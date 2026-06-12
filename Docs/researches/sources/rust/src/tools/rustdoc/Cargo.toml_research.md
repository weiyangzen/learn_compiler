# Research: sources/rust/src/tools/rustdoc/Cargo.toml

## Purpose

Defines the rustdoc tool wrapper crate that links to `librustdoc` while avoiding binary-name conflicts during Cargo execution.

## Important APIs and Data Structures

The manifest declares package `rustdoc-tool`, edition 2024, a binary named `rustdoc_tool_binary` at `main.rs`, dependency `rustdoc = { path = "../../librustdoc" }`, and a `jemalloc` feature forwarding to `rustdoc/jemalloc`.

## Control Flow

Cargo builds the wrapper binary and links the local librustdoc crate. The explicit binary name prevents Cargo's Windows dynamic-library path behavior from selecting the wrong rustdoc executable.

## Dependencies

Depends on the local `librustdoc` crate, Cargo edition 2024 support, and optional jemalloc feature propagation.

## Integration Points

Integrated with the Rust build system as the tool-level rustdoc entry point.

## Risks

Risks include path dependency movement, feature-name drift in librustdoc, and the wrapper name contract being broken by manifest edits.

## Test and Build Signals

Signals are successful `cargo check`/tool build and executing the produced binary to reach `rustdoc::main`.
