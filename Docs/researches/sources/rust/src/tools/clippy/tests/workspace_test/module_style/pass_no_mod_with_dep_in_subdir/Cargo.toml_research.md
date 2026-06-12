# Research: sources/rust/src/tools/clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/Cargo.toml

## Purpose
Manifest for a fixture binary crate that should pass `mod_module_files` while depending on a subdirectory path dependency. The source currently has 10 lines and 255 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
The manifest API is Cargo metadata: package name/version/edition, workspace membership, binary targets, and dependency declarations. Key entries include `name = "pass-no-mod-with-dep-in-subdir"`, `version = "0.1.0"`, `edition = "2018"`, `publish = false`, `dep-with-mod = { path = "dep_with_mod"}`.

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
