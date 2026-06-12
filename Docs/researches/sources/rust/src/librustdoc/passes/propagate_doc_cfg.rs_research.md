# Research: sources/rust/src/librustdoc/passes/propagate_doc_cfg.rs

## Purpose
This pass propagates `#[doc(cfg(...))]` and related cfg state from parent contexts to child clean items when the `doc_cfg` feature is enabled.

## Important APIs/Data Structures
`PROPAGATE_DOC_CFG` is the pass descriptor. `CfgPropagator` implements `DocFolder` with a mutable `CfgInfo` stack and an `impl_cfg_info` map keyed by `ItemId` for placeholder impl handling. Helpers `add_only_cfg_attributes` and `add_cfg_state_attributes` filter HIR attributes down to cfg-relevant state.

## Control Flow
`propagate_doc_cfg` returns the crate unchanged unless `cx.tcx.features().doc_cfg()` is active. The folder saves the current cfg state for each item, restores placeholder impl cfg contexts when the real impl is visited, records placeholder contexts for later, and calls `merge_with_parent_attributes` for normal items. Parent attributes are loaded for impls, inlined items, and exported macros where rustdoc's item placement can detach an item from its original lexical context.

## Dependencies
The pass depends on rustc HIR attributes, `CfgInfo`, clean `ItemKind`, inline attribute helpers `load_attrs` and `merge_attrs`, `FxHashMap`, `DocFolder`, and `DocContext`.

## Integration Points
It runs in the default pass list before stripping private placeholder impl items. Its output populates `item.inner.cfg`, which renderers and later passes consume.

## Risks
Detached items, reexports, exported macros, and generated impl placement can lose cfg context if parent attribute merging is incomplete. Incorrect state restore would leak cfg conditions across siblings.

## Test/Build Signals
No local tests are defined. Compile-time coverage validates API use; behavior should be exercised by rustdoc tests involving `doc_cfg`, reexports, macros, and impl blocks.
