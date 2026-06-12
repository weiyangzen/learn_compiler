# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lsp/semantic_tokens.rs

## Purpose

`semantic_tokens.rs` defines rust-analyzer's semantic-token legend, modifier bitsets, token builder, and token-delta diffing helpers. It supports both standard LSP token types/modifiers and rust-analyzer custom token categories with standard fallbacks.

## Important APIs and Data Structures

- `define_semantic_token_types!` generates `types`, `SUPPORTED_TYPES`, and `standard_fallback_type`.
- `define_semantic_token_modifiers!` generates `modifiers`, `SUPPORTED_MODIFIERS`, and `LAST_STANDARD_MOD`.
- `ModifierSet` stores the semantic-token modifier bitset and can strip custom modifiers through `standard_fallback`.
- `SemanticTokensBuilder` encodes absolute LSP ranges into relative `SemanticToken` entries and returns `SemanticTokens` with a result ID.
- `diff_tokens` produces a compact `Vec<SemanticTokensEdit>` between old and new token streams.
- `type_index` maps a `SemanticTokenType` into its legend index.

## Control Flow

The type and modifier macros declare the exact legend order used by LSP capabilities and token encoding. Custom token types may specify fallback standard token types; custom modifiers are placed after standard modifiers. `ModifierSet` sets bits by locating a modifier in `SUPPORTED_MODIFIERS`, and `standard_fallback` clears all bits at or beyond the custom-modifier boundary.

`SemanticTokensBuilder::push` converts each token's range into LSP delta encoding relative to the previous token. The first token is absolute from line/character zero; later tokens store line deltas and, for same-line tokens, start-character deltas. Token length is computed from same-line start/end characters, because LSP semantic tokens cannot span multiple lines.

`diff_tokens` finds a common prefix and suffix between old and new token arrays. If a change remains, it emits one edit whose start/delete counts are multiplied by five because each semantic token serializes as five u32 fields.

## Dependencies

The file depends on `lsp_types` semantic-token structs and standard token constants plus `std::ops`. It is used by capability advertisement and outbound conversion code, and its diff output is consumed by semantic-token delta handlers in `request.rs`.

## Integration Points

`capabilities.rs` advertises `SUPPORTED_TYPES` and `SUPPORTED_MODIFIERS` as the semantic-token legend. `to_proto::semantic_tokens` must use `type_index`, `ModifierSet`, and `SemanticTokensBuilder` with the same ordering. `handlers/request.rs` uses cached full tokens and `to_proto::semantic_token_delta`, which relies on `diff_tokens`, to answer delta requests.

## Risks

Legend order is protocol-visible: changing it changes token meanings for clients unless coordinated. `type_index` and modifier bit assignment unwrap on unknown types/modifiers, so conversion code must only pass supported values or fall back first. Builder logic assumes non-overlapping, sorted, single-line token ranges. Delta edits use token-array units converted to serialized u32 offsets; mistakes here can corrupt client token caches.

## Test and Build Signals

Local tests cover `diff_tokens` insertions and removals at the beginning, middle, and end. Broader signals are correct semantic highlighting in clients, valid full/delta token refreshes, custom-token fallback behavior when non-standard tokens are disabled, and no panics from unsupported token types or modifiers during highlighting conversion.
