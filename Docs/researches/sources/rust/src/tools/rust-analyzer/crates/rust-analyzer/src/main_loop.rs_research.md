# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/main_loop.rs

## Purpose

`main_loop.rs` is rust-analyzer's central event loop. It owns dispatch from the LSP connection and internal worker channels into request handlers, notification handlers, VFS updates, diagnostics, flycheck output, test-run output, project discovery, workspace fetching, cache priming, and deferred tasks.

The file enforces responsiveness policy: formatting gets a dedicated fast path, typing-related requests use latency-sensitive execution, long-running operations are queued, and many noisy events are coalesced in a single loop turn before downstream refreshes are emitted.

## Important APIs/Data Structures

- `main_loop(config, connection)` initializes platform/profiling details and starts `GlobalState::run`.
- `Event` is the multiplexed event enum for LSP messages, worker `Task`s, VFS loader messages, flycheck messages, test results, discovery messages, deferred tasks, and delayed workspace fetches.
- `DeferredTask` currently covers `CheckIfIndexed` and `CheckProcMacroSources` work that must run after changes are processed.
- `DiagnosticsTaskKind` distinguishes syntax and semantic diagnostic batches by generation.
- `Task` is the main worker-to-loop message enum: responses, retries, diagnostics, test discovery, cache priming progress, workspace/build/proc-macro progress, project discovery requests, and build-dependency change signals.
- `DiscoverProjectParam` identifies discovery by buildfile or path.
- `PrimeCachesProgress` tracks indexing/cache priming begin/report/end.
- `GlobalState::run`, `next_event`, `handle_event`, `handle_task`, `handle_vfs_msg`, `handle_deferred_task`, `handle_flycheck_msg`, `handle_cargo_test_msg`, `on_request`, and `on_notification` are the core control surfaces.

## Control Flow

Startup logs the initial config, optionally adjusts Windows thread priority, configures DHAT profiling, creates `GlobalState`, registers did-save watching if configured, and requests an initial workspace fetch unless external discovery config owns workspace discovery.

`next_event` first drains formatting responses with `try_recv` so editor-blocking formatting requests are answered quickly. It then uses `crossbeam_channel::select!` over the LSP inbox, task pools, deferred task queue, VFS loader, flycheck, tests, discovery, and delayed workspace fetch receiver.

`handle_event` records timing, dispatches the event by variant, and coalesces repeated task/VFS/flycheck/test/discovery messages with `try_recv` loops. After event handling, if VFS is done it may switch workspaces and process changes. When the server becomes quiescent it starts initial flycheck and optionally cache priming, refreshes semantic tokens/code lens/inlay hints/diagnostics, updates diagnostics/tests for open documents, and triggers garbage collection when idle.

Long-running operation queues are advanced at the end of each loop turn. Workspace fetches are started when auto-reload/discovery permits them. Build-data and proc-macro fetches wait until workspace fetching is not in progress. Cache priming starts from its own queue.

`on_request` registers every request, handles shutdown specially, and then builds a `RequestDispatcher` chain. Mutating requests run synchronously on the main thread; typing-sensitive simple handlers also run on the main thread; formatting runs on the formatting thread; semantic latency-sensitive requests use higher-priority pool tasks; the rest use normal dispatcher paths with retry policy depending on staleness tolerance.

`on_notification` uses `NotificationDispatcher` to route cancellation, document open/change/close/save, config/workspace-folder/file-watch changes, flycheck commands, and test abort notifications.

## Dependencies

This file depends on `GlobalState`, `Config`, LSP server/types, handler dispatchers, handler modules, VFS loader messages, diagnostics generation/fetching, flycheck, project discovery, reload progress enums, test runner messages, line/VFS URL conversion helpers, `to_proto`, `from_proto`, and `lsp_ext` protocol extensions.

It also relies on `TaskPool`/format pool channels stored in `GlobalState`, `OpQueue` instances for fetch/build/proc-macro/cache-priming sequencing, and `reload.rs` methods such as `is_quiescent`, `fetch_workspaces`, `fetch_build_data`, `fetch_proc_macros`, and `switch_workspaces`.

## Integration Points

Every LSP feature integrates here through the request and notification dispatcher chains. Adding a new request, notification, background task, or progress stream usually requires adding a `Task`/`Event` variant or a dispatcher entry here.

VFS integration happens in `handle_vfs_msg`, which updates file contents only when a file is not currently client-owned in `mem_docs`, tracks minicore text, debounces workspace fetches, and reports root scanning progress.

Diagnostics and test explorer integration is driven from open in-memory documents after project or mem-doc changes. Diagnostics use worker tasks and generation IDs; tests use `to_proto::test_item` before sending `lsp_ext::DiscoveredTests`.

Flycheck integration maps cargo diagnostics into native diagnostic storage and reports progress with per-flycheck tokens. Test runner integration converts cargo test state into `lsp_ext::ChangeTestState`, output append, and run-end notifications.

## Risks

The loop is responsible for ordering and coalescing. Reordering workspace switches, `process_changes`, queue advancement, or refresh notifications can produce stale analysis, duplicated reloads, missing diagnostics, or client refresh storms.

Deadlocks or responsiveness regressions are possible if main-thread handlers start doing heavy semantic work, if formatting no longer gets priority, or if long-running work accidentally runs in the main loop.

Quiescence checks gate flycheck, cache priming, diagnostics, tests, and status. A bug in quiescence conditions can either start expensive work too early or leave the client permanently waiting.

Document ownership is subtle: VFS loader changes must not overwrite `mem_docs` content. Mistakes here desynchronize editor buffers and analysis.

The dispatcher retry policy is feature-specific. Marking a stale-sensitive request as retryable, or a safe request as non-retryable, affects latency and correctness under edits.

## Test/Build Signals

This file has no local unit-test module in the listed file. Validation is mostly integration-level: LSP request/notification tests, document-change tests, workspace reload tests, diagnostics/flycheck tests, test explorer tests, and manual/editor scenarios around startup, shutdown, config changes, Cargo.toml edits, proc macro rebuilds, and formatting latency.

Useful build signals are compiling the `rust-analyzer` crate, running its LSP handler test suite, and exercising `cargo test -p rust-analyzer` where available. Runtime logs for long loop turns and status/progress notifications are important behavioral signals.
