# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/attrs.rs

## Purpose
This file defines the core lowering model for Rust attributes in `hir-expand`. Its main responsibility is to enumerate attributes in a form usable by macro expansion and item-tree construction, while expanding `cfg_attr` into zero or more effective attributes and preserving enough source mapping information for diagnostics. It also provides convenience parsing helpers for attribute paths, key-value metadata, token-tree inputs, string literal values, and derive-path ranges.

## Important APIs/Data Structures
- `AstPathExt` extends `ast::Path` and `Option<ast::Path>` with `is1`, `as_one_segment`, and `as_up_to_two_segment`, giving attribute and macro code a compact way to inspect simple paths.
- `AstKeyValueMetaExt::value_string` extracts string values from `#[key = "value"]` metadata.
- `expand_cfg_attr` and `expand_cfg_attr_with_doc_comments` are the central attribute enumerators. They unwrap `unsafe(attr)`, evaluate `cfg_attr`, and pass either expanded `ast::Meta` values or doc comments to a callback.
- `is_item_tree_filtered_attr` lists builtin attributes that do not need to participate in name resolution and can be omitted from item-tree attribute storage.
- `collect_item_tree_attrs` applies cfg filtering, strips common builtin attributes, and reports a disabled `cfg` as `CfgExpr`.
- `Attr` is the lowered attribute form: an interned `ModPath`, optional `AttrInput`, and a `SyntaxContext`.
- `AttrInput` distinguishes literal inputs such as `#[path = "x"]` from token-tree inputs such as `#[derive(Clone)]`.
- `AttrId` is an index into the item-tree attribute list and is used to recover the source `ast::Attr`/`ast::Meta` or a specific derive path range.

## Control Flow
Attribute enumeration is stack based. `expand_cfg_attr_with_doc_comments` consumes outer/inner attributes and doc comments, pushes each parsed `ast::Meta`, unwraps nested unsafe metadata, and expands active `cfg_attr` contents back onto the stack in source order. `collect_item_tree_attrs` builds on that traversal: `cfg` attributes can stop collection by returning the disabling predicate, filtered builtin attributes are skipped, and the caller sees only attributes relevant to item-tree/name-resolution consumers. `AttrId::find_attr_range*` replays the same collection process and counts only item-tree attributes until it reaches the stored index.

## Dependencies
The module depends on `syntax` AST types, `syntax_bridge` for token-tree conversion in derive range recovery, `cfg::{CfgExpr, CfgOptions}` for conditional evaluation, `span` and local `SpanMap` for source mapping, `mbe` punctuation/delimiter types, `intern::Interned`, `smallvec`, `either`, and `itertools`. It also reaches into `ExpandDatabase` for crate cfg options and AST reconstruction.

## Integration Points
`cfg_process.rs` uses `expand_cfg_attr` and `is_item_tree_filtered_attr` while constructing attribute/derive macro inputs. `db.rs` relies on `AttrId` to locate attribute invocations and attribute arguments. `declarative.rs` uses attribute helpers to read `rustc_macro_transparency`. Other hir layers can use `Attr` and `AttrInput` as stable lowered forms detached from raw syntax.

## Risks
The filtered-attribute list is correctness-sensitive: an attribute must not be shadowable by a macro if it is filtered out before name resolution. `AttrId` assumes the same collection policy is replayed later; any drift in filtering or cfg expansion can make IDs point at the wrong attribute and trigger a panic. `cfg_attr` expansion preserves the outer `ast::Attr`, so diagnostics must remember that one source attribute can produce multiple effective metadata entries. String unescaping returns `None` on malformed escapes, so callers must not assume every string-looking literal has a usable value.

## Test/Build Signals
This file has no local `#[cfg(test)]` module. Build coverage comes from Rust type checking and integration tests exercising attribute collection, cfg filtering, derive diagnostics, and macro input lowering. Useful validation signals are successful `hir-expand` tests involving `cfg_attr`, derive range mapping, `#[path]`, doc comments, and attribute macro resolution.
