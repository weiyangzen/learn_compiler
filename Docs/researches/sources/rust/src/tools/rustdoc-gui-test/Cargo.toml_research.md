# Research: sources/rust/src/tools/rustdoc-gui-test/Cargo.toml

## Purpose

Defines the `rustdoc-gui-test` helper crate used to build rustdoc GUI test documentation and run browser UI tests.

## Important APIs and Data Structures

The manifest declares package metadata and dependencies on local `build_helper`, local `compiletest`, `getopts`, and `walkdir`.

## Control Flow

Cargo resolves the local helper crates and registry dependencies before compiling the CLI implemented in `src/main.rs` and argument parsing in `src/config.rs`.

## Dependencies

Depends on Rust source-tree local crates and Cargo 2021-edition semantics.

## Integration Points

Integrated with rustdoc GUI testing infrastructure and the source paths under `tests/rustdoc-gui` referenced by the implementation.

## Risks

Risks include local path dependency movement and mismatch between the manifest and implementation imports.

## Test and Build Signals

Signals are `cargo check` for this manifest and successful invocation with required paths to node, yarn, rust source, output directory, initial cargo, and jobs.
