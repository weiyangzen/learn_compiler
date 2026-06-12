# Research: sources/rust/tests/run-make-cargo/sanitizer-cfi-build-std-clang/cross-lang-integer-normalization-not-abort/Cargo.toml

## Purpose

`sources/rust/tests/run-make-cargo/sanitizer-cfi-build-std-clang/cross-lang-integer-normalization-not-abort/Cargo.toml` is the Cargo manifest for the `cross-lang-integer-normalization-not-abort` test crate. In this group it supports rustc run-make or run-make-cargo coverage rather than a shipped application.

## Important APIs and Data Structures

- Package name `cross-lang-integer-normalization-not-abort` with edition `2021`.
- Manifest records `name = "cross-lang-integer-normalization-not-abort"`, `version = "0.1.0"`, `edition = "2021"`, `members = ["."]`, `resolver = "2"`.
- The manifest has no third-party dependency entries in the inspected dependency sections.

## Control Flow

Cargo reads the manifest, resolves the local package and dependency graph, then invokes rustc according to the adjacent run-make recipe or direct cargo test command. The file itself is declarative; control flow is Cargo package selection, target discovery, and feature/dependency resolution.

## Dependencies

Dependencies are Cargo's TOML manifest parser, rustc's test toolchain, the crate's local source tree, and any listed dependency packages or path dependencies. Lockfiles in the same test directory pin resolution where present.

## Integration Points

It integrates with compiletest `run-make-cargo` scenarios and with adjacent `rmake.rs` scripts that set target triples, flags, environment variables, and expected outputs.

## Risks

Risks are metadata skew with adjacent source files, stale lockfiles, or target/dependency changes that alter what the run-make scenario is actually testing.

## Test and Build Signals

Build signals include `cargo metadata` for `cross-lang-integer-normalization-not-abort`, the specific run-make-cargo test passing, and Cargo failing early if the manifest is malformed or inconsistent with a lockfile.
