# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lsp/utils.rs

## Purpose

`lsp/utils.rs` contains shared LSP boilerplate used by the main loop and handlers. It provides small protocol helpers, progress/message reporting methods on `GlobalState`, text-document change application, and completion edit overlap validation.

## Important APIs/Data Structures

- `invalid_params_error` builds an `LspError` with the LSP `InvalidParams` code.
- `notification_is<N>` checks an incoming `lsp_server::Notification` method against an LSP notification type.
- `Progress` models work-done progress phases: `Begin`, `Report`, and `End`; `Progress::fraction` converts done/total counts to a bounded fraction.
- `GlobalState::show_message` sends either a simple `window/showMessage` notification or an actionable `ShowMessageRequest` with an "Open server logs" action.
- `GlobalState::show_and_log_error` logs errors and reports them to the client, optionally hinting that logs have more detail.
- `GlobalState::poke_rust_analyzer_developer` exposes developer-facing errors only for source builds configured with `POKE_RA_DEVS`.
- `GlobalState::report_progress` emits LSP work-done progress notifications, creating the token first for `Begin`.
- `apply_document_changes` applies LSP `TextDocumentContentChangeEvent` batches to current file text.
- `all_edits_are_disjoint` validates that completion main edits, completion additional edits, and caller-supplied additional edits do not overlap.

## Control Flow

`show_message` branches on `config.open_server_logs()` and the caller's `show_open_log_button` flag. In actionable mode it sends `ShowMessageRequest`; if the selected action is returned, it sends `lsp_ext::OpenServerLogs`. Otherwise it sends a normal `ShowMessage` notification.

`report_progress` first checks `config.work_done_progress()`. It computes percentage from a fraction, derives a token from a cancellation token or `rustAnalyzer/<title>`, sends `WorkDoneProgressCreate` on `Begin`, constructs the correct `WorkDoneProgress` variant, and sends a `$/progress` notification.

`apply_document_changes` handles full-document replacements before ranged edits. If any change has `range == None`, the last full replacement becomes the new base text and all earlier changes are ignored. Ranged edits are applied sequentially. A mutable `LineIndex` is rebuilt only when the cached index is no longer valid for the next edit's end line, which supports clients that send reverse-sorted edits while avoiding unnecessary index rebuilds.

`all_edits_are_disjoint` extracts the completion main edit range, validates insert/replace prefix constraints, appends completion additional edits and external additional edits, sorts by start/end positions, and checks adjacent ranges do not overlap.

## Dependencies

This file depends on `lsp_server`, `lsp_types`, local `LspError`, `from_proto::text_range`, `lsp_ext`, `GlobalState`, and line-index types (`LineIndex`, `LineEndings`, `PositionEncoding`). It uses `triomphe::Arc` to update the shared line index in `apply_document_changes`.

## Integration Points

The main loop uses `notification_is` for logging/debug formatting and imports `Progress` for VFS, fetch, build, proc macro, flycheck, and indexing progress. Error/reporting helpers are called from reload, main-loop task handling, discovery handling, and other `GlobalState` paths that need client-visible feedback.

`apply_document_changes` is the core helper for `textDocument/didChange` handling, where LSP text changes must be converted into the VFS/mem-doc representation. `all_edits_are_disjoint` is used by completion/code paths that must respect LSP's non-overlap constraints for additional text edits.

## Risks

Incorrect change application can desynchronize rust-analyzer's in-memory text from the editor, causing wrong analysis and destructive edits. Edge cases include mixed full/ranged change batches, UTF-16 offsets, reverse-ordered ranges, and ranges spanning multiple lines.

Progress reporting assumes fractions are in `0.0..=1.0` and asserts; callers passing unbounded values can panic. The message path also assumes request/response JSON can be parsed as `ShowMessageRequest` results before sending `OpenServerLogs`.

`all_edits_are_disjoint` must preserve LSP's insert/replace invariants. A false positive may let invalid completion edits reach clients; a false negative may suppress useful edits.

## Test/Build Signals

In-file tests cover `apply_document_changes` and completion edit disjointness, including empty completions, joint edits, and disjoint edits. Focused validation should run the rust-analyzer crate tests for `lsp::utils::tests::*`; broader signals are did-change notification integration tests and completion tests that exercise additional edit validation.
