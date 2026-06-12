# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/extern_block.rs

## Purpose
This file emits inlay hints for implicit `unsafe` in extern blocks and extern block items. It supports the language distinction between block-level and item-level unsafety.

## Important APIs/Data Structures
The APIs are `extern_block_hints`, `fn_hints`, and `static_hints`, with shared construction in `item_hint`. Hints use `InlayKind::ExternUnsafety` and lazy `TextEdit` values that insert `unsafe`.

## Control Flow
`extern_block_hints` checks for an extern block without an existing `unsafe` token, verifies it has an ABI and resolves semantically, then inserts a before-ABI hint. `fn_hints` and `static_hints` check that the item has neither explicit `safe` nor `unsafe`, verify the item belongs to an extern block through semantic resolution, and emit an item-level hint. `item_hint` also inserts block-level `unsafe` if the containing extern block lacks it.

## Dependencies
The file depends on `FamousDefs` for semantic access, syntax extern block/function/static AST nodes, `SyntaxToken`, and `ide_db::text_edit::TextEdit`.

## Integration Points
The inlay hint traversal calls these functions for extern blocks and their items. It emits the same inlay kind for block and item hints so clients can group them as extern unsafety hints.

## Risks
The edit for an item hint can modify two locations: the item and the containing extern ABI. Clients must apply the full lazy edit atomically. The code depends on semantic resolution to distinguish real extern-block items from syntactically similar functions/statics.

## Test/Build Signals
Tests cover unadorned and already-adorned extern blocks, public items, explicit `unsafe`, explicit `safe`, statics, and functions.
