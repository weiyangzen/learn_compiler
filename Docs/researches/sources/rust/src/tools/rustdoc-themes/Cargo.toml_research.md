# Research: sources/rust/src/tools/rustdoc-themes/Cargo.toml

## Purpose

Defines the tiny `rustdoc-themes` binary crate used to validate theme fragments from rustdoc CSS.

## Important APIs and Data Structures

The manifest declares package name/version/edition and a binary named `rustdoc-themes` with `main.rs` as its path. It has no external dependencies.

## Control Flow

Cargo compiles a standalone binary using only the Rust standard library.

## Dependencies

Depends on Cargo 2021-edition semantics and the adjacent `main.rs` source file.

## Integration Points

Integrated with rustdoc theme checking workflows that pass a rustdoc binary path and CSS path.

## Risks

Risks are low; moving the binary path or adding dependencies would require manifest updates.

## Test and Build Signals

Signals are `cargo check` for the crate and running the binary with a rustdoc executable plus a CSS file containing theme markers.
