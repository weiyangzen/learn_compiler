# Research: sources/rust/src/tools/collect-license-metadata/Cargo.toml

## Purpose
Cargo manifest for the `collect-license-metadata` tool crate, defining its package metadata and dependencies used for SPDX/REUSE parsing and serialization. The source currently has 12 lines and 355 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
The manifest API is Cargo metadata: package name/version/edition, workspace membership, binary targets, and dependency declarations. Key entries include `name = "collect-license-metadata"`, `version = "0.1.0"`, `edition = "2021"`, `description = "Runs the reuse tool and caches the output, so rust toolchain devs don't need to have reuse installed"`, `license = "MIT OR Apache-2.0"`, `anyhow = "1.0.65"`, `serde = { version = "1.0.147", features = ["derive"] }`, `serde_json = "1.0.85"`.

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
