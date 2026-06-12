# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/Cargo.toml

## Purpose
This manifest defines the `ide-diagnostics` crate, which renders rust-analyzer diagnostics and fixits for IDE consumption.

## Important APIs/Data Structures
The manifest declares the package metadata, disables library doctests, and exposes two features: an empty default set and `in-rust-tree`.

## Control Flow
There is no runtime control flow. Build behavior is controlled by Cargo dependency resolution, feature flags, workspace metadata, and workspace lint configuration.

## Dependencies
External dependencies include `cov-mark`, `either`, `itertools`, `serde_json`, and `tracing`. Local workspace dependencies include `stdx`, `syntax`, `cfg`, `hir`, `ide-db`, and `paths`. Test dependencies include `expect-test`, `test-utils`, and `test-fixture`.

## Integration Points
The crate sits between HIR diagnostics and IDE-facing source changes. It relies on `hir` for semantic diagnostic data, `syntax` for AST ranges and generated nodes, and `ide-db` for file ranges, assists, text edits, imports, and source changes.

## Risks
Dependency changes can affect diagnostic rendering and fix generation across many handlers. The `in-rust-tree` feature is declared but empty here, so behavior changes likely come from cfg checks elsewhere.

## Test/Build Signals
Workspace lints apply. Handler files contain unit tests driven by `test-fixture`, `expect-test`, and local diagnostic test helpers.
