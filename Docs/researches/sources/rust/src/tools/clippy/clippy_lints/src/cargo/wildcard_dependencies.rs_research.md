# Research: sources/rust/src/tools/clippy/clippy_lints/src/cargo/wildcard_dependencies.rs

## Purpose
This file implements detection for `WILDCARD_DEPENDENCIES`, warning when a manifest dependency uses a wildcard version requirement.

## Important APIs/data structures
The main API is `pub(super) fn check(cx, metadata)`. It inspects `metadata.packages[0].dependencies`, compares dependency requirements against `semver::VersionReq::parse("*")`, and emits the lint for matching non-git dependencies.

## Control flow
The checker iterates the root package dependency list from cargo metadata. For each dependency, it requires a parsed wildcard version requirement, a source entry, and a source representation that does not start with `git`. Matching dependencies produce diagnostics identifying the dependency with an unconstrained version.

## Dependencies
The file depends on `cargo_metadata`, `semver`, `LateContext`, `DUMMY_SP`, and Clippy diagnostics. It does not parse the TOML source itself, so diagnostics are manifest-level rather than span-precise.

## Integration points
`cargo/mod.rs` calls this after `MetadataCommand::new().no_deps().exec()` because direct manifest dependency entries are enough for this lint.

## Risks
The check is intentionally simple and focused on literal wildcard requirements in the root package. It skips git dependencies and does not scan every package in the metadata list. `DUMMY_SP` limits source precision.

## Test/build signals
Tests should cover root package wildcard dependencies, git dependency suppression, non-wildcard broad requirements, missing sources, and root package dependency kinds. Build signals come from cargo metadata and semver field compatibility.
