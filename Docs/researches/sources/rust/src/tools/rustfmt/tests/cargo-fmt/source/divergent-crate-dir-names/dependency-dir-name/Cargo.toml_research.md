# Research: sources/rust/src/tools/rustfmt/tests/cargo-fmt/source/divergent-crate-dir-names/dependency-dir-name/Cargo.toml

## Purpose
Cargo manifest fixture used by cargo-fmt or module-resolution tests to model package, workspace, dependency, or path layout behavior.

## Important APIs/Data Structures
The important data is Cargo TOML metadata: name="dependency-crate-name"; version="0.1.0"; edition="2018". Dependency/path entries: subdep-crate-name={ path = "subdep-dir-name" }; indexmap="1.0.2"; rusty-hook="0.8.4".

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
