# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/workspace.rs

## Purpose

`workspace.rs` lowers project discovery data into the crate graph representation used by rust-analyzer. It accepts Cargo manifests, `rust-project.json` manifests, and detached Rust files, discovers sysroot/toolchain metadata, computes VFS package roots, runs or stores build-script data, and creates `CrateGraphBuilder` plus proc-macro loading metadata.

## Important APIs and Data Structures

- `PackageRoot` records local/external VFS include and exclude roots.
- `ProjectWorkspace` stores a `ProjectWorkspaceKind`, `Sysroot`, `rustc_cfg`, optional toolchain `Version`, target data, cfg overrides, extra includes, and `set_test`.
- `ProjectWorkspaceKind` distinguishes Cargo workspaces, json workspaces, and detached files; Cargo also stores cargo metadata errors, build scripts, and optional rustc-source workspace data.
- Loading APIs include `load`, `load_inline`, `load_detached_file`, and `load_detached_files`.
- Workspace APIs include `run_build_scripts`, `run_all_build_scripts`, `set_build_scripts`, `manifest_or_root`, `workspace_root`, `manifest`, `buildfiles`, `to_roots`, `n_packages`, `to_crate_graph`, `eq_ignore_build_data`, and `is_json`.
- Graph builders include `project_json_to_crate_graph`, `cargo_to_crate_graph`, `detached_file_to_crate_graph`, `handle_rustc_crates`, `add_target_crate_root`, `sysroot_to_crate_graph`, and dependency helper functions.

## Control Flow

`ProjectWorkspace::load` dispatches by manifest type. Cargo loading discovers or constructs a sysroot, resolves the workspace root with `cargo locate-project`, loads cargo config, queries targets/toolchain, and then uses scoped threads to fetch rustc cfgs, target data, optional rustc-source metadata, sysroot workspace data, cargo metadata, and cargo environment. Json loading performs the analogous rustc/sysroot queries against the json project. Detached file loading builds a minimal workspace and opportunistically treats the file as a Cargo script when metadata succeeds.

`to_crate_graph` dispatches by workspace kind. Json workspaces add declared crates, merge crate cfgs, cfg groups, target-specific cfgs, env overrides, crate attrs, sysroot public deps, and proc-macro paths. Cargo workspaces add one crate per usable package target, inject Cargo and rustc-tool environment variables, attach build-script cfg/env/proc-macro outputs, wire target-to-lib and package dependency edges, delay selected dev-dependency edges, and optionally graft rustc-private crates. Detached files get one local crate plus public sysroot deps.

Sysroot handling recursively lowers Cargo/json/stitched sysroot workspaces, prunes them to public language crates and proc-macro dependencies, and then extends the caller graph. Dependency insertion is intentionally tolerant: failed edge insertion is logged rather than panicking.

## Dependencies

The file depends on `base_db` crate graph types, `cfg` options and diffs, interned symbols, path wrappers, semver versions, toolchain command helpers, Cargo metadata structures, project-json structures, sysroot models, build-script/proc-macro outputs, cargo environment injection helpers, and tracing. It also relies on filesystem reads, scoped thread spawning, `serde_json` decoding, `anyhow` contexts, and rustc/cargo command output helpers.

## Integration Points

`ProjectWorkspace` is the bridge from external build systems to rust-analyzer's database-facing crate graph. It integrates Cargo metadata, `rust-project.json`, cargo scripts, sysroot source loading, build scripts, proc-macro server discovery, VFS root calculation, target cfg discovery, target data loading, and rustc-private source support. The test fixtures in this group exercise the json and Cargo graph output paths.

## Risks

Workspace loading runs multiple external command queries in parallel, so error handling must preserve useful diagnostics without making optional rustc-source failures fatal. Crate graph construction must avoid dependency cycles, duplicate rustc-private edges, and invalid non-member dev-target edges. Sysroot pruning must retain all crates reachable from public deps and proc-macro support. Build-script data can be absent, stale, or failed, especially for proc macros. Cfg overrides, `set_test`, target-specific cfg queries, and crate-name normalization all affect semantic analysis in visible ways.

## Test and Build Signals

Useful signals include successful project-model builds, cargo metadata loading with and without dependencies, rust-project json fixture tests, and stable rendered crate graph snapshots. The listed output fixtures show expected graph shapes for Cargo hello-world, cfg groups, crate attrs, and cfg override behavior. Additional runtime signals are correct VFS roots, correct `CARGO_*` env injection, local crates receiving `rust_analyzer` and optional `test`, library/test/bin/example dependency edges, and proc-macro paths reporting `NotYetBuilt` or build failures rather than panics.
