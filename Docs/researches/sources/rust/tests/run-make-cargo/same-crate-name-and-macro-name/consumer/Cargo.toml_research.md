# Research: sources/rust/tests/run-make-cargo/same-crate-name-and-macro-name/consumer/Cargo.toml

## Purpose

`sources/rust/tests/run-make-cargo/same-crate-name-and-macro-name/consumer/Cargo.toml` is the Cargo manifest for the `consumer` test crate. In this group it supports rustc run-make or run-make-cargo coverage rather than a shipped application.

## Important APIs and Data Structures

- Package name `consumer` with edition `implicit Cargo default`.
- Manifest records `name = "consumer"`, `version = "0.1.0"`, `mylib_v1 = { path = "../mylib_v1", package = "mylib" }`, `mylib_v2 = { path = "../mylib_v2", package = "mylib" }`.
- Dependencies include `mylib_v1`, `mylib_v2`.

## Control Flow

Cargo reads the manifest, resolves the local package and dependency graph, then invokes rustc according to the adjacent run-make recipe or direct cargo test command. The file itself is declarative; control flow is Cargo package selection, target discovery, and feature/dependency resolution.

## Dependencies

Dependencies are Cargo's TOML manifest parser, rustc's test toolchain, the crate's local source tree, and any listed dependency packages or path dependencies. Lockfiles in the same test directory pin resolution where present.

## Integration Points

It integrates with compiletest `run-make-cargo` scenarios and with adjacent `rmake.rs` scripts that set target triples, flags, environment variables, and expected outputs.

## Risks

Risks are metadata skew with adjacent source files, stale lockfiles, or target/dependency changes that alter what the run-make scenario is actually testing.

## Test and Build Signals

Build signals include `cargo metadata` for `consumer`, the specific run-make-cargo test passing, and Cargo failing early if the manifest is malformed or inconsistent with a lockfile.
