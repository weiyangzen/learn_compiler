# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/lib.rs

## Purpose
This file is the public root of the `project-model` crate. It documents the crate's role, declares modules, re-exports key project model APIs, implements manifest discovery, shared command output handling, cfg override parsing, and top-level configuration types.

## Important APIs and Data Structures
- Public modules include `project_json` and `toolchain_info::{rustc_cfg, target_data, target_tuple, version}`.
- Internal modules include build dependencies, Cargo config, Cargo workspace, env, manifest path, sysroot, and workspace lowering.
- `ProjectManifest` identifies `rust-project.json`, `.rust-project.json`, `Cargo.toml`, or Cargo script `.rs` manifests.
- `ProjectJsonFromCommand` carries discovered JSON project data and the build file that produced it.
- `InvocationStrategy` selects per-workspace versus once-per-command build-script invocation.
- `CfgOverrides` applies global or crate-name-specific `cfg::CfgDiff`s.
- `RustSourceWorkspaceConfig` selects sysroot source loading through Cargo metadata or custom JSON.
- `toolchain_info::QueryConfig` selects Cargo-mediated or direct rustc toolchain queries.

## Control Flow
`ProjectManifest::from_manifest_file` classifies a path by filename or `.rs` extension after ensuring it has a parent through `ManifestPath`. `discover` searches parent directories for `rust-project.json`, then `.rust-project.json`, then `Cargo.toml`; if no parent Cargo manifest is found, it scans one child-directory level for Cargo manifests. `discover_single` enforces exactly one result, and `discover_all` de-duplicates and sorts results across input paths. `utf8_stdout` runs commands, validates status, includes stderr in errors, and returns trimmed UTF-8 stdout. `parse_cfg` converts flag or quoted key-value cfg strings into `CfgAtom`.

## Dependencies
This root depends on `anyhow`, filesystem and process standard APIs, `paths`, `rustc_hash`, `cfg`, `intern`, and all internal modules. The toolchain query config references `ManifestPath`, `Sysroot`, and `CargoConfigFile`.

## Integration Points
The re-export list defines the crate's external surface for rust-analyzer workspace loading. Manifest discovery is the entry point from paths to project kinds. `utf8_stdout` is shared by Cargo config, sysroot, and toolchain query code. `CfgOverrides` is consumed when lowering project data into crate graphs.

## Risks
Discovery order gives `rust-project.json` precedence over Cargo manifests and only scans one child level for Cargo manifests, which is deliberate but can surprise unusual layouts. `parse_cfg` requires quoted values and rejects malformed key-value cfgs. `utf8_stdout` trims stdout, which is correct for command probes but unsuitable for output where trailing whitespace matters.

## Test and Build Signals
`src/tests.rs` covers crate graph construction and cfg overrides. Module-local tests in config/env/toolchain files cover supporting helpers. Build signals include the crate root compiling with and without `in-rust-tree`.
