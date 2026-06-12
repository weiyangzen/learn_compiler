# Research: sources/rust/src/tools/rust-analyzer/crates/load-cargo/Cargo.toml

## Purpose
This manifest defines the `load-cargo` crate, which loads Cargo workspaces into a static rust-analyzer analysis database for library-style use.

## Important APIs and Data Structures
The manifest names the crate `load-cargo` and describes it as loading Cargo projects into rust-analyzer. Its source exports configuration and loading APIs such as `LoadCargoConfig`, `ProcMacroServerChoice`, `load_workspace_at`, `load_workspace`, and `load_workspace_into_db`.

## Control Flow
Cargo compiles this as a library with workspace metadata and lints. The optional `in-rust-tree` feature enables the same feature on `hir-expand` and activates `rustc_private` support in source.

## Dependencies
External dependencies include `anyhow`, `crossbeam-channel`, `itertools`, and `tracing`. Workspace dependencies include `hir-expand`, `ide-db`, `proc-macro-api`, `project-model`, `span`, `tt`, `vfs-notify`, `vfs`, and `intern`.

## Integration Points
The crate sits between Cargo/project modeling, VFS loading, proc macro loading, and the `RootDatabase`. It is explicitly noted as a public API consumed by external tools.

## Risks
Manifest dependency changes can break external consumers or feature combinations. The `in-rust-tree` feature ties this crate to rustc-tree build contexts. Because it is public API, semver-like caution is needed despite version `0.0.0`.

## Test/Build Signals
Build with `cargo test -p load-cargo` validates the manifest and source integration. Feature builds should include `--features in-rust-tree` in contexts where rustc-private dependencies are available.
