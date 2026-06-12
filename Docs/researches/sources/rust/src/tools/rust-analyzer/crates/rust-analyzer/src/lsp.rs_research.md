# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lsp.rs

## Purpose

`lsp.rs` is the root module for custom LSP definitions and protocol conversion helpers. In this file specifically, it defines LSP submodules, a request error type, and the stable completion-item hash used by completion resolve.

## Important APIs and Data Structures

- Public submodule `ext` defines rust-analyzer LSP extensions.
- Crate-private submodules are `capabilities`, `from_proto`, `semantic_tokens`, `to_proto`, and `utils`.
- `LspError` stores an LSP error code and message and implements `Display` plus `std::error::Error`.
- `completion_item_hash` hashes stable completion properties into a 20-byte `TentHash` digest.
- The hash includes snippet/deprecation/call-info flags, label parts, kind tag, lookup string, detail, completion relevance, reference-match mode, and imports to add.

## Control Flow

`LspError::new` is a simple constructor used by handlers to return LSP-style errors through `anyhow`. `completion_item_hash` constructs a `TentHash`, writes discriminants and string lengths before string bytes, delegates relevance hashing to an inner helper, encodes reference-completion mode and text size when present, then encodes import paths and underscore aliases before finalizing.

The function intentionally excludes edits, source ranges, and documentation from the hash. This allows completion resolve to match an item even if the editor changed the buffer enough for ranges to shift, while still distinguishing semantically important completion candidates.

## Dependencies

The file depends on `hir::Mutability`, `ide` completion structures, `ide_completion` relevance enums, `tenthash`, and Rust formatting/error traits. It organizes local LSP submodules consumed by request/notification handlers.

## Integration Points

`completion_item_hash` is paired with `lsp_ext::CompletionResolveData` and `handlers/request.rs::handle_completion_resolve`, where an incoming completion resolve request is matched against freshly computed completions. `LspError` is used by formatting, rename/code-action resource checks, and edit-overlap failures to attach LSP error codes.

## Risks

Hash stability is a compatibility boundary between completion production and completion resolve. Adding or removing fields can make old resolve data fail to match, while omitting a distinguishing field can resolve the wrong item. The hash uses native-endian byte encodings internally; it is not intended as a cross-version persistence format. `LspError` code choices must match client expectations or failures may appear as generic internal errors.

## Test and Build Signals

There are no direct tests in this file. Useful signals are completion resolve successfully filling documentation/details/import edits after buffer edits, no false matches between similarly labeled completions, and handler tests surfacing precise LSP error codes for invalid requests or unsupported resource operations.
