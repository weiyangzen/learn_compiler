# Research: sources/rust/src/tools/compiletest/Cargo.toml

## Purpose
Cargo manifest for the `compiletest` crate and binary, listing bootstrap/test-harness dependencies and the `src/bin/main.rs` entry path. The source currently has 51 lines and 1200 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
The manifest API is Cargo metadata: package name/version/edition, workspace membership, binary targets, and dependency declarations. Key entries include `name = "compiletest"`, `version = "0.0.0"`, `edition = "2024"`, `doctest = false`, `name = "compiletest"`, `path = "src/bin/main.rs"`, `test = false`, `anstyle-svg = "0.1.11"`.

## Control Flow
Cargo reads this file before compilation to resolve package identity, target layout, workspace behavior, and path dependencies. In fixture crates, that manifest shape is the behavior under test.

## Dependencies
Depends on Cargo manifest semantics and any path dependencies declared in `[dependencies]`.

## Integration Points
Consumed by Clippy workspace integration tests, Cargo, or bootstrap when building the corresponding tool crate.

## Risks
Changing package names, editions, or path dependency locations can invalidate integration tests that assert exact workspace/dependency behavior.

## Test/Build Signals
`cargo metadata`, `cargo check`, or the surrounding Clippy/compiletest test that enters this manifest directory.
