# Research: sources/rust-clippy/clippy_dev/src/release.rs

## Purpose
This file implements release version bumping for selected Cargo manifests in the Clippy repository.

## Important APIs/data structures
The public API is `bump_version(Version)`. `CARGO_TOML_FILES` lists manifests to update. The implementation uses `parse_cargo_package`, `FileUpdater`, `UpdateStatus`, and `Version::toml_display`.

## Control flow
`bump_version` increments the minor component of the passed `Version`, iterates all configured manifests, parses each package section, and replaces only the quoted version range when present. Files without a version range are copied unchanged.

## Dependencies
It depends on the lightweight TOML parser in `utils.rs`, fixed manifest paths, and correct `Version` parsing from `ClippyInfo`.

## Integration points
`main.rs` dispatches `ReleaseSubcommand::BumpVersion` here after discovering the current Clippy version.

## Risks
The parser is not a full TOML parser and expects simple package `version = ...` formatting. The file list must be kept in sync with release policy.

## Test/build signals
Signals are changed manifest versions and successful workspace build after bumping. A diff should show only intended version fields.
