# Research: sources/rust/src/tools/clippy/clippy_dev/src/release.rs

## Purpose
This file implements the release helper that bumps Clippy crate versions across a fixed set of Cargo manifests.

## Important APIs/Data Structures
`CARGO_TOML_FILES` lists the manifests to update. The only public function, `bump_version`, accepts a `Version`, increments its `minor` field, and writes the updated TOML-format version string. It uses `FileUpdater`, `UpdateStatus`, and `parse_cargo_package`.

## Control Flow
`bump_version` mutates the supplied `Version`, creates a `FileUpdater`, and iterates over each configured manifest. For every file, it parses the `[package]` section, preserves the file when no version range is found, or replaces exactly the parsed version range with the new quoted `0.x.y` string.

## Dependencies
The file depends on `crate::utils` for manifest parsing and safe in-place updating, plus `std::fmt::Write` for string formatting.

## Integration Points
This is part of the `cargo dev` release workflow and must stay aligned with the set of Clippy crates that publish or track release versions.

## Risks
The manifest list is hard-coded, so newly added crates can be missed. `parse_cargo_package` is a lightweight TOML scanner, not a full TOML parser. The function increments only `minor`, so callers must pass the pre-release base version intentionally.

## Test/Build Signals
Build coverage comes from `clippy_dev`. Useful validation includes running the release command in check or fixture mode and verifying that only package version ranges in the listed manifests change.
