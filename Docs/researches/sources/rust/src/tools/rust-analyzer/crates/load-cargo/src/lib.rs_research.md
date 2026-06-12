# Research: sources/rust/src/tools/rust-analyzer/crates/load-cargo/src/lib.rs

## Purpose
This crate loads a Cargo workspace into a `RootDatabase`, VFS, crate graph, source roots, and optional proc macro client. It is a public library API for external tools that want rust-analyzer analysis without live incremental project updates.

## Important APIs and Data Structures
`LoadCargoConfig` controls build-script output loading, proc macro server choice, cache prefill, worker threads, and proc macro process count. `ProcMacroServerChoice` selects sysroot, explicit server path, or disabled proc macros. Main APIs are `load_workspace_at`, `load_workspace`, `load_workspace_into_db`, `load_proc_macro`, `ProjectFolders`, and `SourceRootConfig`. `Expander` adapts `proc_macro_api::ProcMacro` to `hir_expand::proc_macro::ProcMacroExpander`.

## Control Flow
`load_workspace_at` discovers and loads a manifest, optionally runs build scripts, and delegates to `load_workspace`. `load_workspace` creates a `RootDatabase` and delegates to `load_workspace_into_db`. The database-loading path starts VFS notification loading, starts or records failure for a proc macro server, converts the project workspace to a crate graph while synchronously loading root files, loads proc macros per crate, configures project folders, waits for VFS loading, applies file text/source roots/crate graph/proc macros to the database, and optionally primes caches.

## Dependencies
The module depends on `project_model` for Cargo workspace modeling, `vfs` and `vfs-notify` for file loading, `ide_db` for database changes and crate graph storage, `hir_expand` for proc macro traits and span resolution, `proc_macro_api` for server communication, `crossbeam-channel` for loader messages, `itertools` for root processing, `intern::Symbol` for proc macro names, and `span`/`tt` for macro expansion spans and token trees.

## Integration Points
`ProjectFolders::new` translates workspace package roots, build files, uncovered virtual workspace roots, user config files, and global excludes into VFS loader entries and source-root configuration. `SourceRootConfig::partition` and `source_root_parent_map` feed the database with local/library roots and parent maps. `Expander::expand` serves proc macro subrequests for local paths, source text, line/column, byte ranges, span sources, and span parents.

## Risks
Source-root deduplication and parent mapping are subtle, especially with overlapping roots and cycles. Proc macro loading can fail independently from workspace loading, so callers must handle disabled or missing macros. Span subrequests are marked non-incremental in places and may require full file text or global resolution. The proc macro protocol reconstructs `SyntaxContext` from raw values, which is unsafe if protocol data is malformed.

## Test/Build Signals
Local tests load rust-analyzer itself, assert a nontrivial crate count, and exercise source-root parent mapping with unrelated roots, nested roots, missing parents, nonlocal roots, identical root ids, and circular-looking configurations. Useful validation is `cargo test -p load-cargo`, plus manual loading of workspaces with build scripts and proc macros enabled.
