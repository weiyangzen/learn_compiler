# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/tests.rs

## Purpose
This file contains integration-style tests for project-model lowering from Cargo metadata and `rust-project.json` fixtures into `base_db::CrateGraphBuilder` and proc-macro path data.

## Important APIs and Data Structures
- Helpers `load_cargo`, `load_cargo_with_overrides`, and `load_rust_project` build crate graphs from test fixtures.
- `load_workspace_from_metadata` constructs a `ProjectWorkspace` from fixture `cargo_metadata::Metadata`.
- `get_test_json_file` loads JSON fixtures and replaces `$ROOT$` placeholders with platform-specific absolute paths.
- `rooted_project_json` creates a `ProjectJson` rooted at the fixture root.
- `to_crate_graph` supplies a synthetic path-to-`FileId` mapper.
- `check_crate_graph` normalizes paths and Cargo path then compares against `expect-test` snapshot files.

## Control Flow
Cargo tests deserialize metadata fixtures, build a `CargoWorkspace`, wrap it in `ProjectWorkspaceKind::Cargo` with empty build scripts and sysroot, lower to crate graph, normalize output, and compare snapshots. JSON tests deserialize `ProjectJsonData`, construct `ProjectJson`, lower through `ProjectWorkspaceKind::Json`, and compare snapshots or simply validate parsing. De-duplication tests merge crate graphs from identical or overlapping workspaces and assert expected graph sizes. The sysroot smoke test discovers and loads the real sysroot, then lowers a Cargo workspace with that sysroot attached.

## Dependencies
The file depends on `expect-test`, `cargo_metadata`, `base_db`, `cfg`, `intern`, `paths`, `rustc_hash`, `serde`, `span`, and public project-model APIs including `CargoWorkspace`, `ProjectJson`, `ProjectWorkspace`, `Sysroot`, and `WorkspaceBuildScripts`.

## Integration Points
These tests verify that the project-model crate's public construction paths produce stable crate graph output. Fixture files under `test_data` and expected output files under `test_data/output` are the test oracle.

## Risks
Snapshot tests can be sensitive to path normalization, Cargo binary path, ordering, and fixture schema changes. `smoke_test_real_sysroot_cargo` depends on the host toolchain and installed `rust-src`, though discovery may try to load it. Environment mutations in other tests could affect real sysroot or Cargo path behavior.

## Test and Build Signals
Key tests cover Cargo hello-world with wildcard and selective cfg overrides, standard Cargo hello-world, rust-project hello-world, labeled project parsing, cfg groups, crate attrs, crate graph de-duplication, and real sysroot loading. Passing snapshots signal stable lowering semantics.
