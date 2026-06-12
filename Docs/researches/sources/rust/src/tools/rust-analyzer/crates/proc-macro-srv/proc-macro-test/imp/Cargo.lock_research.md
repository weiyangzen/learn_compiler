# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/imp/Cargo.lock

## Purpose

Pins the dependency graph for the nested `proc-macro-test-impl` fixture crate.

## Important APIs and Data Structures

The lockfile uses Cargo lock format version 4 and contains only the root package `proc-macro-test-impl` version `0.0.0`.

## Control Flow

Cargo consumes this file during the fixture build to avoid dependency resolution drift. There is no executable control flow in the file itself.

## Dependencies

Depends only on Cargo lockfile semantics and the adjacent `imp/Cargo.toml`; the fixture has no third-party dependencies.

## Integration Points

Used by `proc-macro-test/build.rs` when it copies the fixture into a staging directory and builds the proc-macro dylib.

## Risks

The main risk is metadata skew if the package name or lockfile format no longer matches the manifest or Cargo version. Because there are no dependencies, supply-chain drift is not a concern.

## Test and Build Signals

Signals are `cargo build --locked` for the fixture and successful nested fixture compilation from the parent build script.
