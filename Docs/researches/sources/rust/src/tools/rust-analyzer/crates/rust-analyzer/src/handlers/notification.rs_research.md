# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/handlers/notification.rs

## Purpose

`notification.rs` implements rust-analyzer's LSP notification handlers. These entry points mutate `GlobalState` for client-side document lifecycle events, workspace/configuration changes, file-watcher notifications, flycheck control, cancellation, and test-run cancellation.

## Important APIs and Data Structures

- Public handler functions include `handle_cancel`, `handle_work_done_progress_cancel`, `handle_did_open_text_document`, `handle_did_change_text_document`, `handle_did_close_text_document`, `handle_did_save_text_document`, `handle_did_change_configuration`, `handle_did_change_workspace_folders`, `handle_did_change_watched_files`, `handle_cancel_flycheck`, `handle_clear_flycheck`, `handle_run_flycheck`, and `handle_abort_run_test`.
- `GlobalState` is the central mutable state: memory documents, VFS, diagnostics, semantic-token cache, flycheck handles, workspace fetch queues, build-data queues, loader invalidation, and test session state are all reached through it.
- `DocumentData` stores opened document version and bytes. `ConfigChange` and `Config` drive client configuration reload. `FetchWorkspaceRequest` controls workspace reloading. `RunFlycheckParams` carries optional document scope.
- `run_flycheck` is the main internal helper for selecting and scheduling check-on-save work.

## Control Flow

Document notifications first convert LSP URLs through `from_proto::vfs_path`. Open inserts `DocumentData`, rejects duplicate opens, marks excluded files in the VFS, otherwise writes text into the VFS and may enqueue indexing checks. Change requires an existing memory document, updates the LSP version before VFS notification, applies incremental edits with the negotiated encoding, and writes changed bytes back to VFS. Close removes the memory document, clears native diagnostics for the file if known, drops semantic-token cache for the URI, and invalidates the loader path.

Save resolves the file and source root, may refetch build data for script rebuilds, may refetch workspaces for manifest or detached-file changes, and then delegates to `run_flycheck` if check-on-save is active. If a save URI cannot be converted and workspace flycheck is enabled, all flycheck handles are restarted.

Configuration change ignores notification params, requests `workspace/configuration`, applies the received `rust-analyzer` JSON into a cloned config, records config errors, and calls `update_configuration`. Workspace-folder changes remove and add roots in the mutable config, then rediscover and fetch workspaces when there are no linked projects or detached files. Watched-file changes deduplicate URIs, invalidate loader paths, and restart workspace flychecks when a changed file is outside every configured workspace root.

`run_flycheck` only runs for non-excluded VFS files. For `InvocationStrategy::Once`, it restarts the sole flycheck handle. For `PerWorkspace`, it computes a target/package from `TargetSpec`, may run a package-specific flycheck, optionally finds dependent workspaces through crate reverse dependencies and crate roots, and falls back to all flychecks if no specific workspace was selected. The actual selection work is scheduled on the task pool and protected with `catch_unwind`.

## Dependencies

This file depends on `lsp_types` notification parameter types, `lsp_server::RequestId` conversion, `vfs` paths and change kinds, `mem_docs`, `reload::should_refresh_for_change`, `target_spec`, `flycheck` invocation and package types, `itertools::unique`, `triomphe::Arc`, and protocol utilities in `lsp::from_proto` and `lsp::utils::apply_document_changes`.

## Integration Points

The handlers are invoked by the LSP dispatch layer and are the main bridge from client push events into `GlobalState`. They feed the VFS and analysis invalidation path, keep in-memory documents authoritative while open, drive workspace reload queues, restart cargo/check diagnostics, clear semantic-token caches, and coordinate test-run shutdown notifications through `lsp_ext::EndRunTest`.

## Risks

Version ordering matters in `handle_did_change_text_document`: the memory version is updated before VFS publication so downstream diagnostics and resolves see the post-edit version. URL conversion failures are intentionally ignored in several handlers, so non-file or unsupported URIs can silently no-op. Flycheck selection is complex and easy to over-trigger or under-trigger for detached files, project-json workspaces, non-library Cargo targets, and reverse dependencies. The background flycheck task captures snapshots and handles panics, but stale snapshots can still make check targeting conservative.

## Test and Build Signals

Useful signals are successful rust-analyzer crate compilation, LSP lifecycle tests around open/change/close/save, flycheck behavior under `Once` and `PerWorkspace`, and integration scenarios where manifest saves refetch workspaces. There are no local unit tests in this file, so regressions are mostly caught through handler dispatch tests, VFS/mem-doc tests, flycheck integration tests, and editor-driven smoke tests for diagnostics and cancellation.
