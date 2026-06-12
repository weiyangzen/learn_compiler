# Research: sources/rust/src/tools/llvm-bitcode-linker/Cargo.toml

## Purpose
This manifest defines `llvm-bitcode-linker`, a self-contained linker pipeline for LLVM bitcode intended for embedded or special targets.

## Important APIs/data structures
The package uses edition 2024, is unpublished, and exposes both a library and a binary under standard layout. It declares command-line parsing, error handling, and tracing dependencies.

## Control flow
Cargo builds `src/lib.rs` and `src/bin/llvm-bitcode-linker.rs`. Runtime behavior links, optimizes, and compiles bitcode through external LLVM tools.

## Dependencies
Dependencies are `anyhow`, `tracing`, `tracing-subscriber`, `clap` with derive, and `thiserror`.

## Integration points
The library exports `Session`, `Optimization`, and `Target`; the binary imports those exports for the CLI.

## Risks
Edition 2024 and external LLVM tool assumptions require a modern toolchain environment. The crate is not intended for crates.io publication.

## Test/build signals
Build success verifies crate wiring. Runtime signals require `llvm-link`, `opt`, and `llc` in `PATH`.
