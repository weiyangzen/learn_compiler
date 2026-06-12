# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/examples/minimal_lsp.rs

## Purpose
This example implements a minimal Language Server Protocol server on top of `lsp-server`. It demonstrates initialization, full-document sync, diagnostics, completion, hover, goto-definition, formatting through rustfmt, shutdown handling, and manual packet testing.

## Important APIs/Data Structures
- `main` creates a stdio `Connection`, advertises `ServerCapabilities`, initializes the client, runs `main_loop`, and joins IO threads.
- `main_loop` owns a `FxHashMap<Url, String>` document cache and dispatches incoming `Message` values.
- `handle_notification` handles `textDocument/didOpen` and `textDocument/didChange`, updates the cache, and publishes a dummy diagnostic.
- `handle_request` handles goto-definition, completion, hover, formatting, and unknown-method errors.
- `publish_dummy_diag`, `run_rustfmt`, `full_range`, `send_ok`, and `send_err` are helper functions.
- LSP types come from `lsp_types`; protocol transport and response wrappers come from `lsp_server`.

## Control Flow
The server starts on stdio, sends capabilities through the lsp-server initialization helper, then loops over received messages. Requests first pass through `handle_shutdown`, then method-specific handlers send responses. Notifications update cached full document text and emit diagnostics. Formatting retrieves the cached document, pipes it to `rustfmt --emit stdout`, and returns a single full-file `TextEdit`. Shutdown waits for the paired exit notification through `Connection::handle_shutdown`.

## Dependencies
The example depends on `lsp-server`, `lsp-types`, `serde_json`, `anyhow`, `rustc-hash`, and `toolchain::command`. At runtime, formatting depends on a working `rustfmt` executable. The manual test script provides a packet sequence that exercises this example.

## Integration Points
This file is a reference consumer of the public `lsp-server` API. It shows how downstream servers combine `Connection`, `Message`, request IDs, responses, and lsp-types method constants into an explicit dispatch loop.

## Risks
- It stores full document text only and ignores incremental edit ranges, matching its advertised full-sync capability.
- Formatting uses `text.lines()` and `chars().count()` for the replacement range, which is adequate for the example but not a full production position model.
- Missing `didOpen` before formatting produces an error instead of a response with detailed recovery.
- External `rustfmt` failures are surfaced as request handling errors and logged.

## Test/Build Signals
Build with `cargo check -p lsp-server --example minimal_lsp` or run with `cargo run --example minimal_lsp` from the crate. `examples/manual_test.sh` sends a complete packet sequence and should produce responses for completion, hover, definition, formatting, shutdown, and diagnostics.
