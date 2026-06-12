# Research: sources/rust/src/tools/clippy/tests/workspace_test/subcrate/Cargo.toml

## Purpose
Manifest for a small subcrate that depends on the fixture path dependency, exercising workspace dependency traversal. The source currently has 6 lines and 98 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
The manifest API is Cargo metadata: package name/version/edition, workspace membership, binary targets, and dependency declarations. Key entries include `name = "subcrate"`, `version = "0.1.0"`, `path_dep = { path = "../path_dep" }`.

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
