# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lsp/ext.rs

## Purpose

`ext.rs` defines rust-analyzer-specific LSP extensions and a few customized standard requests whose response payloads differ from `lsp_types`. It is the schema contract between the server handlers and rust-analyzer-aware clients.

## Important APIs and Data Structures

- Request marker enums implement `lsp_types::request::Request` with `METHOD`, `Params`, and `Result` for analyzer status, memory usage, workspace reload, proc-macro rebuild, debug views, test discovery/run, macro expansion, memory layout, matching brace, module navigation, join lines, on enter, runnables, related tests, SSR, code action, hover, external docs, Cargo.toml navigation, move item, workspace symbol, on-type formatting, and failed obligations.
- Notification marker enums implement `Notification` for discovered tests, test-run output/state/end/abort, flycheck control, server logs, and server status.
- Payload structs include `TestItem`, `Runnable`, `CargoRunnableArgs`, `ShellRunnableArgs`, `CodeAction`, `SnippetWorkspaceEdit`, `SnippetTextEdit`, `Hover`, `CommandLinkGroup`, `ExternalDocsResponse`, `WorkspaceSymbolParams`, `CompletionResolveData`, and `InlayHintResolveData`.
- `Health` implements `BitOrAssign` to combine server health states with error dominating warning and warning dominating ok.

## Control Flow

This file is mostly declarative. Each marker enum binds a method string to serializable parameters and result types. Serde attributes define wire format: many structs use camelCase, `RunnableArgs` is tagged by `kind`, some responses are untagged for compatibility, optional fields are skipped, and resolve payload fields use defaults to tolerate clients that drop false values.

Customized standard requests are represented where rust-analyzer extends the normal payload. Code actions use `SnippetWorkspaceEdit` and `SnippetTextEdit` so snippet edits and annotations can travel through code-action responses. Hover uses normal hover fields plus action command groups. Workspace symbols add rust-analyzer search scope/kind fields. On-type formatting returns snippet text edits rather than plain text edits.

## Dependencies

The file depends on `lsp_types`, `serde`, `paths::Utf8PathBuf`, `rustc_hash::FxHashMap`, and standard `ops`. It is consumed by handlers in `request.rs` and `notification.rs`, conversion code in `to_proto`/`from_proto`, capability advertisement, and client command configuration.

## Integration Points

Every `METHOD` string here must match dispatch registration and client expectations. Request handlers return or accept these types directly, while `capabilities.rs` advertises selected experimental features. Test runner notifications, flycheck commands, hover actions, runnables, and code-action resolve all depend on these schemas remaining stable.

## Risks

This file defines protocol compatibility. Renaming fields, changing serde tagging, or changing method strings breaks clients. Untagged enums can deserialize ambiguously if shapes overlap. Resolve payloads must use defaults for booleans and optional fields because some clients reserialize false values poorly. `RunnableArgs` explicitly uses a `kind` tag because shell and cargo runnable shapes can otherwise overlap structurally.

## Test and Build Signals

Local tests verify Cargo and shell runnable JSON round trips and ensure the `kind` tag distinguishes structurally similar runnable payloads. Broader signals are successful serde round trips for extension payloads, client compatibility tests for hover/code-action/runnables/test explorer, and dispatch tests confirming every method maps to the correct handler type.
