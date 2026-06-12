# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lsp/capabilities.rs

## Purpose

`capabilities.rs` advertises rust-analyzer server capabilities and wraps client capabilities in query methods used throughout configuration and handler code. It centralizes LSP feature negotiation, position encoding selection, standard capability flags, and rust-analyzer experimental capability probes.

## Important APIs and Data Structures

- `server_capabilities(config: &Config) -> ServerCapabilities` builds the server's advertised LSP capability set.
- `ClientCapabilities(lsp_types::ClientCapabilities)` is a wrapper with feature-probe methods.
- Server capabilities include text sync, hover, completion, signature help, declarations/definitions, references, symbols, code actions, code lens, formatting, on-type formatting, selection/folding/rename, workspace folders, will-rename file operations, call hierarchy, semantic tokens, inlay hints, diagnostics, and experimental rust-analyzer features.
- Client probe methods include negotiated encoding, resource operation support, completion/inlay resolve fields, dynamic registration support, location links, folding options, hierarchical symbols, code-action literals/resolve, work-done progress, will-rename, change annotations, diagnostics, semantic/inlay/code-lens refresh, markdown hover, snippets, insert-replace, and experimental flags.

## Control Flow

`server_capabilities` reads `Config` and `config.caps()` to adapt advertised support. It selects LSP position encoding from negotiated UTF-8/UTF-16/UTF-32, advertises incremental sync, conditionally omits save registration when the client supports dynamic registration, adapts completion resolve behavior for Neovim, toggles range formatting based on rustfmt configuration, publishes semantic-token legends from `semantic_tokens`, and lists rust-analyzer experimental features in JSON.

`ClientCapabilities` methods use nested `Option` traversal with conservative defaults. `negotiated_encoding` prefers UTF-8, then UTF-32, and falls back to UTF-16. Resolve-provider probes derive supported fields via `CompletionFieldsToResolve` and `InlayFieldsToResolve`. Experimental capabilities are read from `clientCapabilities.experimental` either as booleans or deserialized typed values.

## Dependencies

The file depends on `lsp_types` capability structures, `serde_json`, `ide` resolve-field bitsets, `ide_db::FxHashSet` and `WideEncoding`, local `Config` and `RustfmtConfig`, `line_index::PositionEncoding`, `lsp::ext`, and `lsp::semantic_tokens`.

## Integration Points

Server capabilities are re-exported by `lib.rs` and sent during LSP initialization. `Config` stores `ClientCapabilities`, and handlers consult these probes to decide response shapes, allowed edits, formatting support, semantic-token behavior, hover actions, code-action resolution, diagnostics, and refresh requests. The semantic-token legend must match token indices emitted by `semantic_tokens.rs` and `to_proto`.

## Risks

Capability mismatches can cause hard client failures: advertising unsupported resource operations or resolve behavior leads to invalid edits, while under-advertising disables features. Neovim-specific completion resolve handling is a client compatibility branch that must stay aligned with observed client behavior. The UTF encoding preference is observable in every range/offset conversion. Experimental feature names are de facto protocol and must stay compatible with clients.

## Test and Build Signals

There are no direct tests in this file. Signals include initialization JSON matching expected capabilities, correct UTF encoding negotiation with different clients, code actions using literals only when supported, range formatting advertised only when enabled, semantic-token legend consistency, and client-specific smoke tests for VS Code, Neovim, and clients using experimental rust-analyzer capabilities.
