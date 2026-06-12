# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/reload.rs

## Purpose

`reload.rs` owns project loading and workspace/crate-graph transitions for rust-analyzer. It handles mutable project state: fetching linked or discovered workspaces, running build scripts, loading proc macros, switching active workspaces, configuring file watching and VFS roots, rebuilding crate graphs, reloading flycheck, and deriving server status.

The file is designed for best-effort service while the project model is incomplete or changing. It allows rust-analyzer to keep serving requests during slow `cargo metadata`, build-script, and proc-macro work.

## Important APIs/Data Structures

- `ProjectWorkspaceProgress`, `BuildDataProgress`, and `ProcMacroProgress` are worker progress enums consumed by `main_loop.rs` as `Task` variants.
- `GlobalState::is_quiescent` checks whether VFS, workspace fetching, build data, proc macros, discovery, and VFS config progress are idle/complete.
- `GlobalState::update_configuration` swaps config, updates analysis cache settings, and requests reloads when linked projects, cargo config, flycheck config, or cfg-test settings change.
- `GlobalState::current_status` builds `lsp_ext::ServerStatusParams` with health, quiescence, and user-visible warnings/errors.
- `fetch_workspaces`, `fetch_build_data`, and `fetch_proc_macros` spawn background worker tasks and send progress back through the task pool sender.
- `switch_workspaces` applies fetched workspace/build-script results, configures client/server file watching, spawns proc-macro clients, updates VFS loader config, and calls `recreate_crate_graph`.
- `recreate_crate_graph` builds `CrateGraphBuilder`, records crate graph file dependencies, handles initial/disabled proc macro states, or queues proc macro loading.
- `finish_loading_crate_graph`, `fetch_workspace_error`, `fetch_build_data_error`, and `reload_flycheck` complete and report reload state.
- Free functions `ws_to_crate_graph`, `should_refresh_for_change`, and private `eq_ignore_underscore` support crate graph construction, reload triggering, and proc-macro ignore matching.

## Control Flow

Configuration changes first update stored config and analysis cache settings. If the project-defining parts changed, a workspace fetch operation is requested through an `OpQueue`. The main loop later starts `fetch_workspaces`, which loads every linked manifest or inline project JSON, removes duplicate equivalent workspaces, adds detached files, optionally triggers project discovery for buildfiles, and returns results.

`switch_workspaces` consumes the last workspace fetch result. If loading failed and there was already an active workspace, it preserves the old workspace unless a forced crate graph reload is requested. If the workspace identity is unchanged but build-script data is fresh and matches the active workspace pointer, it applies build scripts. If workspace identity changed, it replaces `self.workspaces`, optionally queues build-data fetching, and may delay crate-graph rebuild until build scripts complete.

When switching proceeds, it registers file watchers if the client owns watching, builds `ProjectFolders`, spawns proc-macro servers when needed, configures the VFS loader, updates source-root metadata, and recreates the crate graph. `recreate_crate_graph` records file dependencies while resolving paths through VFS, marks incomplete graphs when files are missing, applies disabled/not-yet-built proc-macro errors for initial or disabled macro expansion, or queues proc-macro loading.

Proc macro loading uses configured ignored macros and per-workspace proc-macro clients. For each proc macro path result, it loads expansions or records errors into `ProcMacrosBuilder`, then sends a `ChangeWithProcMacros` back to the main loop for application.

`current_status` aggregates many independent health signals: disabled auto-reload with pending changes, changed build deps, build-data errors, config errors, flycheck errors, missing workspace discovery, workspace load errors, MSRV issues, cargo/sysroot/rustc_private errors, and proc-macro server failures/exits.

`should_refresh_for_change` decides whether filesystem changes should trigger project refresh. Cargo files, configured additional paths, `.cargo/config`, created/deleted implicit Rust targets, and target directories matter; ordinary Rust file modifications generally do not.

## Dependencies

This file depends on project-model types (`ProjectWorkspace`, `ProjectWorkspaceKind`, `WorkspaceBuildScripts`, `ManifestPath`, `project_json`), cargo loading helpers (`ProjectFolders`, `load_proc_macro`), analysis database/crate graph types (`ChangeWithProcMacros`, `ProcMacrosBuilder`, `CrateGraphBuilder`, `ProcMacroPaths`, `ProcMacroLoadingError`), proc macro client spawning, LSP file watcher types, VFS paths/change kinds, config types, flycheck handles/config, `GlobalState`, `Task`, and `OpQueue::Cause`.

## Integration Points

`main_loop.rs` drives this module through operation queues and progress tasks. Request/notification handlers update configuration or request workspace/proc-macro reloads, which end up here.

The VFS loader receives configs generated by `switch_workspaces`. The analysis host receives crate graph and proc macro changes from `recreate_crate_graph` and `fetch_proc_macros` completion. Flycheck is restarted from `finish_loading_crate_graph` and `reload_flycheck`.

Client file watching is dynamically registered from workspace roots, Cargo manifests, user config paths, and project-json build files. Project discovery integrates through `DiscoverProjectParam` messages when buildfile/path discovery is enabled.

## Risks

Workspace/build/proc-macro operations are asynchronous and can become stale. Pointer checks around build-script results protect against applying data to the wrong active workspace, but changes in this logic can reintroduce stale build data or missed reloads.

Partial failure handling is deliberate: a broken new workspace does not replace a previously working one unless appropriate. Simplifying this flow can degrade robustness after invalid Cargo.toml edits.

File watcher registration must match client capability differences for relative patterns. Bad patterns cause missed reloads or excessive file-change traffic.

Proc macro server environment construction is platform/toolchain sensitive. Wrong env merging or sysroot handling can break macro expansion while the rest of analysis appears healthy.

`should_refresh_for_change` is a performance/correctness boundary. Too broad causes reload storms; too narrow misses newly created targets or Cargo configuration changes.

## Test/Build Signals

There are no local in-file tests except downstream coverage of helper behavior through callers. Important validation includes workspace reload tests for Cargo.toml/Cargo.lock edits, build-script changes, proc-macro rebuilds, project-json buildfile watching, detached files, client/server watcher modes, and flycheck restart behavior.

`should_refresh_for_change` deserves focused tests for Cargo files, `.cargo/config`, create/delete of implicit target files and directories, and ordinary modify events. Broader build signals are `cargo test -p rust-analyzer`, project-loading integration tests, and manual startup/reload logs showing progress begin/report/end ordering.
