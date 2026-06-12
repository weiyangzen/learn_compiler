# Research: sources/rust/src/tools/rustfmt/tests/mod-resolver/test-submodule-issue-5119/Cargo.toml

## Purpose
Cargo manifest fixture used by cargo-fmt or module-resolution tests to model package, workspace, dependency, or path layout behavior.

## Important APIs/Data Structures
The important data is Cargo TOML metadata: name="rustfmt-test-submodule-issue"; version="0.1.0"; edition="2018". Dependency/path entries: none in this file.

## Control Flow
Cargo-fmt tests invoke Cargo metadata or cargo-fmt against the fixture tree. Cargo reads this manifest, resolves package/workspace membership and path dependencies, then rustfmt receives the resulting source targets.

## Dependencies
Depends on Cargo TOML semantics and sibling source files in the fixture directory. Path dependencies are intentionally relative when present.

## Integration Points
Integrates with `tests/cargo-fmt/main.rs` or module resolver fixtures to validate how `cargo fmt` discovers crates and workspace members.

## Risks
Relative path changes, package name versus directory name differences, and workspace membership changes can invalidate the scenario while leaving the manifest syntactically valid.

## Test/Build Signals
Signals are successful Cargo metadata resolution and cargo-fmt formatting exactly the expected package sources.
