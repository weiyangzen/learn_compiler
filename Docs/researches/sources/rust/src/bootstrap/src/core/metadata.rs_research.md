# Research: sources/rust/src/bootstrap/src/core/metadata.rs

## Purpose
This file collects Cargo workspace metadata and installs local crate dependency/path information into the bootstrap `Build` structure.

## Important APIs/Data Structures
- `Output`, `Package`, and `Dependency` mirror the subset of `cargo metadata --format-version 1` JSON needed by bootstrap.
- `build(build: &mut Build)` populates `build.crates` and `build.crate_paths`.
- `workspace_members` invokes `cargo metadata` for both the root workspace and `library/Cargo.toml`.
- `Crate` stores local crate name, dependencies, path, and feature names.

## Control Flow
`build` iterates over packages returned by `workspace_members`. Packages with `source.is_none()` are local workspace members. For each local package, it derives the crate directory from `manifest_path`, filters dependencies to local dependencies, collects feature names, inserts the crate by name, and maps its local path back to the crate name. Duplicate paths assert.

`workspace_members` constructs `cargo metadata --no-deps --manifest-path <path>` commands using `build.initial_cargo`, sets `RUSTC_BOOTSTRAP=1`, captures stdout, parses JSON, and combines root and library workspace packages.

## Dependencies
The file depends on `serde_derive`, `serde_json`, `BTreeMap`, `PathBuf`, `command`, and crate-level `Build`, `Crate`, and `t!`.

## Integration Points
Builder path resolution and `should_run` style logic use the crate maps populated here to translate source paths into buildable crates. It depends on the initial cargo configured by bootstrap and the repository's root and library manifests.

## Risks
The parser intentionally only models part of Cargo metadata; new needs require expanding the structs. It assumes local crates have `source = None` and that root plus library metadata cover the needed workspaces. Duplicate crate paths panic, which is useful for invariants but fatal during bootstrap startup.

## Test/Build Signals
There are no direct tests in the listed files. Strong signals are successful `cargo metadata` calls during bootstrap startup and correct path-based crate selection in build/check/test commands.
