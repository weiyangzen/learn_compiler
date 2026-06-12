# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/tests/slow-tests/support.rs

## Purpose
This file provides the slow-test harness for building fixture projects, starting an in-memory rust-analyzer LSP server, sending typed requests, and comparing responses.

## Important APIs and Data Structures
`Project` stores fixture text, temp directory, roots, JSON config, and symlink-root choice. `Server` stores request ids, captured messages, the server thread, in-memory LSP connection, temp dir, and optional user-config lock. Helpers include `project`, `recv_timeout`, `find_mismatch`, and `lines_match`.

## Control Flow
`Project::server_with_lock` creates temp files from fixtures, initializes tracing once, configures client capabilities, applies merged config, rediscovers workspaces, and starts `main_loop` on a worker thread. `Server` sends LSP requests/notifications, buffers incoming messages, waits for workspace status or diagnostics, writes and saves files, and shuts down on drop.

## Dependencies
It depends on `lsp_server`, `lsp_types`, `rust_analyzer::{config,lsp,main_loop}`, `test_utils::FixtureWithProjectMeta`, `crossbeam_channel`, `parking_lot`, `serde_json`, `paths`, `vfs`, `stdx::thread`, and `TestDir`.

## Integration Points
All listed slow tests use this harness. It also runs CLI LSIF through `flags::Lsif::run`.

## Risks
Timeouts hide hangs until 120 seconds or 300 seconds on macOS. JSON comparison sorts arrays and supports wildcards, which is convenient but can mask ordering-sensitive regressions. Process-wide user config env vars require locking.

## Test/Build Signals
The internal `lines_match_works` unit test validates wildcard matching. Broader signal comes from all slow tests depending on reliable server startup, shutdown, request matching, and diagnostics waits.
