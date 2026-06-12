# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/global_state.rs

## Purpose
This file defines rust-analyzer's central mutable language-server state and immutable per-request snapshot. It owns configuration, VFS, analysis database, diagnostics, flycheck, project discovery, task pools, request queues, workspace data, and helper conversions between LSP URLs and internal file IDs.

## Important APIs/data structures
`GlobalState` is the main mutable server state. `GlobalStateSnapshot` is the read-only state passed to request handlers. `FetchWorkspaceRequest`, `FetchWorkspaceResponse`, and `FetchBuildDataResponse` carry project loading results. `Handle<H, C>` enforces drop order for task or loader handles plus receivers. `MiniCoreRustAnalyzerInternalOnly` stores optional minicore text. Public methods include `new`, `process_changes`, `snapshot`, `send_request`, `complete_request`, `send_notification`, `register_request`, `respond`, `cancel`, `publish_diagnostics`, `check_workspaces_msrv`, and snapshot helpers for file IDs, line indexes, versions, paths, target specs, dependencies, and minicore.

## Control flow
`GlobalState::new` initializes task pools, VFS loader, analysis host, channels, config, diagnostics, and operation queues, then applies configuration. `process_changes` drains VFS changes, triggers analysis cancellation in parallel, normalizes line endings, updates the salsa database, processes changed `rust-analyzer.toml` files, enqueues proc-macro checks, and debounces workspace reloads when structure changes. `snapshot` clones cheap shared handles and analysis state for request handlers. Response and notification methods track LSP request queues and send messages to the client. `publish_diagnostics` offloads diagnostic serialization work onto the task pool and patches empty messages.

## Dependencies
The file depends on `ide`, `hir`, `ide_db`, `load_cargo`, `project_model`, `proc_macro_api`, `vfs`, `lsp_server`, `lsp_types`, `parking_lot`, `crossbeam_channel`, `rustc_hash`, `triomphe::Arc`, and many crate-local modules including config, diagnostics, discover, flycheck, reload, task pools, mem docs, target specs, and test runner.

## Integration points
Nearly every server subsystem integrates here. Request dispatchers borrow or snapshot this state. Flycheck and test runner channels are stored here. Project discovery and workspace fetch queues update workspace and crate graph data. Diagnostics publication uses the client sender. File conversion helpers are used throughout LSP handlers and diagnostic mapping.

## Risks
The file coordinates many ownership and concurrency boundaries, so lock ordering, cancellation timing, and stale snapshots are key risks. VFS changes and configuration changes interact with workspace reloads and proc-macro loading. Publishing diagnostics on a worker thread can reorder with other outgoing messages if callers assume synchronous delivery. `file_id_to_url` unwraps path conversion and assumes file IDs correspond to real paths.

## Test/build signals
There are no direct unit tests in this file, but it is exercised by most rust-analyzer integration tests. Practical signals include successful request handling, VFS reload tests, diagnostics publication, flycheck processing, project discovery, and workspace loading. Compiler checks also protect the many cross-module type contracts.
