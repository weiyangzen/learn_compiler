# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/item_tree/attrs.rs

## Purpose
`item_tree/attrs.rs` lowers and queries the subset of attributes needed by item-tree consumers, especially name resolution and macro expansion. It deliberately skips many attributes that are irrelevant for name resolution to keep item trees compact while preserving attribute IDs and cfg cutoff behavior.

## Important APIs and Data Structures
`AttrsOrCfg` represents either enabled attributes (`Enabled { attrs: AttrsOwned }`) or a disabled cfg breakpoint (`CfgDisabled(Box<(CfgExpr, AttrsOwned)>)`) where only attributes up to the disabled cfg are retained.

`AttrsOwned` owns a boxed slice of `hir_expand::attrs::Attr`; `Attrs<'a>` is a lightweight borrowed wrapper with iteration and query helpers. `AttrQuery` filters attributes by simple symbol key and exposes token-tree, string, unescaped string, and existence queries.

`AttrsOrCfg::lower` is the main lowering routine. It uses `collect_item_tree_attrs` to handle `cfg`, `cfg_attr`, and unsafe attribute wrappers, converts meta syntax into `AttrInput`, converts paths to `ModPath`, and records syntax context through a caller-provided span mapper. `AttrsOrCfg::merge` combines injected and source crate attributes in source order and stops correctly on cfg-disabled left-hand input.

## Control Flow
During item lowering, `Ctx::lower_attrs` calls `AttrsOrCfg::lower` for each attribute owner. The collector calls back for every retained meta item, and the callback always pushes an attribute when invoked so `AttrId` indices remain stable. Key-value metas capture literal inputs when available, token-tree metas convert syntax to token trees using proc-macro doc-comment desugaring mode, and path metas store no input.

When extra crate attributes are injected before source crate attributes, `merge` preserves order and cfg cutoff semantics. Consumers call `Attrs::iter` or `iter_after` to recover stable `AttrId`s and use `by_key` for common checks such as `proc_macro` and `proc_macro_attribute`.

## Dependencies
The file depends on `cfg::{CfgExpr, CfgOptions}`, `hir_expand::attrs::{Attr, AttrId, AttrInput, collect_item_tree_attrs}`, interned symbols, syntax AST meta nodes, `syntax_bridge` token-tree conversion, `tt::token_to_literal`, and `DefDatabase` for path lowering. It extends `item_tree::lower::Ctx`.

## Integration Points
`item_tree.rs` stores `AttrsOrCfg` for top-level attrs and item attrs. Name resolution uses these attrs for cfg filtering, macro attributes, derives, visibility-related collection, and proc-macro detection. Pretty printing renders these attrs for item-tree debug tests. `attrs::AttrFlags` later derives semantic flags from these lowered attributes.

## Risks
The biggest correctness risk is `AttrId` stability: skipping callbacks or changing filtered attribute ordering can desynchronize derive and macro invocation tracking. `merge` is explicitly not commutative or associative, so callers must pass attributes in real source order. Literal and token-tree conversion must preserve syntax context for macro hygiene. Filtering too aggressively can remove an attribute needed by name resolution or macro expansion.

## Test/Build Signals
`item_tree/tests.rs` covers crate-attribute ordering and disabled cfg behavior. Macro expansion tests cover derives, proc macro markers, and cfg-sensitive derive expansions. Any change here should run item-tree tests plus macro expansion tests because attribute ID and cfg behavior have broad downstream effects.
