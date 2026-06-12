# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/cfg_process.rs

## Purpose
This file prepares attribute and derive macro input token trees by processing `#[cfg]` and `#[cfg_attr]` attributes before syntax is converted to token trees. It removes cfg-disabled items, expands active `cfg_attr` entries, strips selected attributes, and preserves spans/fixup information needed to reverse temporary syntax repairs after macro expansion.

## Important APIs/Data Structures
- `attr_macro_input_to_token_tree` is the public entry point. It applies syntax fixups, then calls `syntax_node_to_token_tree_modified` with a custom callback.
- `macro_input_callback` builds the callback that walks syntax and decides which tokens to keep, discard, or insert.
- `AstAttrToProcess` stores one source `ast::Attr` range, spans for `#`, brackets, optional `!`, expanded metadata, and progress through generated attributes.
- `ExpandedAttrToProcess` holds a single expanded `ast::Meta`.
- `NextExpandedAttrState` tracks whether generated attribute token insertion has started for the current expanded metadata.
- `ItemIsCfgedOut` is the break marker used when a `cfg` disables the current item.

## Control Flow
`attr_macro_input_to_token_tree` first calls `fixup::fixup_syntax` to make incomplete user code more parseable. The callback then walks syntax preorder. When it sees an attribute owner, it collects its attributes, expands `cfg_attr`, evaluates `cfg`, and determines which item-tree attributes should be stripped via `AttrId` censorship. If a `cfg` evaluates false, the callback skips the subtree and optionally consumes a following comma. While inside an attribute, it reconstructs only the effective expanded attributes by inserting synthetic `#`, optional `!`, and `[` tokens and suppressing source tokens outside the chosen metadata range.

## Dependencies
The module depends on `attrs::{expand_cfg_attr, AttrId, AstPathExt, is_item_tree_filtered_attr}`, crate cfg options, syntax preorder traversal, parser token kinds, span mapping, local token-tree and fixup APIs, and `syntax_bridge::DocCommentDesugarMode`. It uses `OnceCell` to lazily fetch crate cfg options and `SmallVec` for per-attribute expansion lists.

## Integration Points
`db.rs` uses `attr_macro_input_to_token_tree` when lowering attribute macro and derive macro inputs, including speculative expansion. `attrs.rs` supplies the canonical cfg/attribute filtering behavior. `fixup.rs` records fake tokens and undo data so macro output can later be restored before parsing or span mapping.

## Risks
This code must keep attribute indexing aligned with item-tree collection; otherwise censored `AttrId`s can remove the wrong attribute. Reconstructing `cfg_attr` output from original token ranges is delicate because one source attribute may produce multiple attributes. Skipping disabled items and adjacent commas must match syntax contexts such as enum variants and list elements. Attribute macros and derives intentionally differ: derives process all attributes, while attribute macros only process top attributes.

## Test/Build Signals
There are no local tests. Relevant signals are integration tests for proc/attribute macro input, derives with `cfg`/`cfg_attr`, disabled enum variants or fields, and diagnostics/navigation after fixup reversal. Build checks catch callback signature or syntax API drift.
