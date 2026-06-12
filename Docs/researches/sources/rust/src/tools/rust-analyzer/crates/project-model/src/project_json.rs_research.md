# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/project_json.rs

## Purpose
This file implements the `rust-project.json` format, rust-analyzer's custom low-level project description for non-Cargo build systems and generated workspace configurations.

## Important APIs and Data Structures
- `ProjectJson` stores optional sysroot paths, optional nested sysroot project, project root, optional manifest, crates, and runnable templates.
- `ProjectJsonData` is the serializable/deserializable input format.
- `Crate` stores root module, display name, edition, version, dependencies, cfgs, target, env, crate attrs, proc-macro dylib path, workspace membership, include/exclude roots, proc-macro status/cwd, repository, and optional build data.
- `Build` links a crate to build-system-specific label, build file, and `TargetKind`.
- `Runnable` and `RunnableKind` describe external check/run/test/debug command templates.
- `CrateArrayIdx` and `Dep` model dependency edges by index in the JSON crates array.

## Control Flow
`ProjectJson::new` absolutizes paths relative to the provided base path, recursively constructs a nested sysroot project when both sysroot data and sysroot source are present, maps runnables, and converts each serialized crate. For each crate it derives default workspace membership from whether the root module is under the project root, computes include/exclude roots from explicit source data or the root module parent, resolves cfg groups into concrete cfg atoms, maps build data and target kind, and absolutizes proc-macro paths.

Query methods expose crate count, crate iteration, root/manifest paths, crate lookup by root, build-file lookup, label lookup, manifest-or-root, project root, runnable list, and runnable template lookup.

## Dependencies
The file depends on `base_db::{CrateDisplayName, CrateName}`, `cfg::CfgAtom`, `paths`, `rustc_hash`, `serde`, `span::Edition`, and crate-local `ManifestPath` and `TargetKind`.

## Integration Points
`ProjectJson` is one of the top-level `ProjectWorkspaceKind` inputs and is lowered to a `CrateGraph` by workspace code outside this file. It also supports sysroot replacement through `RustSourceWorkspaceConfig::Json` and command templates used by editor runnables.

## Risks
The format intentionally exposes a low-level crate graph and expects external build-system glue to be correct. Dependency indices can become invalid if generated data is inconsistent. Unknown cfg groups are logged and skipped. Default include roots call `root_module.parent().unwrap()`, so root-module paths must have parents. New fields should be optional or defaulted to preserve compatibility.

## Test and Build Signals
`src/tests.rs` loads `hello-world-project.json`, `labeled-project.json`, `cfg-groups.json`, and `crate-attrs.json`, comparing crate graph snapshots or checking parse success. Serde compatibility and cfg parsing are core build/test signals.
