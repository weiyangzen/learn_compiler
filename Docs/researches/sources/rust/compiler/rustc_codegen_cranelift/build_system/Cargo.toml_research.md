# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/Cargo.toml

## Purpose

`build_system/Cargo.toml` defines the `y` helper binary that drives cg_clif preparation, builds, tests, ABI Cafe, benchmarks, and task-marker checks.

## Important APIs/Data Structures

The manifest declares package `y`, edition 2021, a binary target at `main.rs`, an empty `features` table, no dependencies, and a dev profile that disables debug info.

## Control Flow

Cargo compiles `main.rs` as the single binary. The resulting executable parses user commands and delegates to sibling modules without any third-party crates.

## Dependencies

It depends only on the Rust standard library and the source files in `build_system/`. The no-dependency policy keeps the bootstrap helper lightweight and self-contained.

## Integration Points

It integrates with the repository's `y.sh` workflow, `build_system/Cargo.lock`, and all Rust modules listed under `build_system/`.

## Risks

Risks include accidentally adding dependencies that slow or complicate bootstrap, or changing the binary path/name without updating wrapper scripts that expect `y`.

## Test/Build Signals

Build signals are `cargo build --manifest-path build_system/Cargo.toml --locked` and successful command dispatch through `./y.sh prepare`, `build`, `test`, `abi-cafe`, `bench`, or `check-todo`.
