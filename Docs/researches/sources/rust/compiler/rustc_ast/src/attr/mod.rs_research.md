# Research: sources/rust/compiler/rustc_ast/src/attr/mod.rs

## Purpose

`attr/mod.rs` provides constructors, parsers, query helpers, and extension methods for AST attributes and meta items. It bridges raw attribute tokens, compact doc-comment storage, semantic `MetaItem` forms, and common attribute queries used throughout the compiler.

## Important APIs and Data Structures

- Public submodules: `data_structures` and `version`.
- `MarkedAttrs` records processed `AttrId`s in a growable bit set.
- `AttrIdGenerator` creates unique `AttrId` values with an atomic counter.
- `AttributeExt` defines common attribute queries: name, path matching, value string/span, meta item lists, doc string and doc fragment kind, proc-macro classification, and rustdoc-related predicates.
- Constructor functions include `mk_doc_comment`, `mk_attr_from_item`, `mk_attr_word`, `mk_attr_nested_word`, and `mk_attr_name_value_str`.
- Lookup helpers include `filter_by_name`, `find_by_name`, `first_attr_value_str_by_name`, `contains_name`, and `list_contains_name`.
- `Attribute`, `AttrItem`, `MetaItem`, `MetaItemKind`, `MetaItemInner`, and `MetaItemLit` methods parse or expose semantic attribute content.

## Control Flow

Normal attributes dispatch through `AttrKind::Normal`, while sugared doc comments use `AttrKind::DocComment`. `AttributeExt` methods first determine the representation, then either inspect `NormalAttr.item` or synthesize doc-comment behavior. Meta item parsing walks `TokenStreamIter`, accepts paths, parenthesized lists, `=` name/value forms, literals, and invisible delimiter wrappers, and returns `None` when tokens are not valid meta syntax. Constructors build attributes with fresh IDs and, for string name/value attributes, synthesize an AST literal expression. Deprecation and rustdoc helpers inspect parsed meta lists and values for specific symbols.

## Dependencies

This file depends on AST attribute, expression, literal, path, and safety types from `crate::ast`; token and tokenstream types for parsing and reconstruction; `rustc_span` symbols, identifiers, and spans; `GrowableBitSet` for marking; `SmallVec`, `ThinVec`, and `thin_vec` for compact collections; `comments::may_have_doc_links`; and literal escaping utilities.

## Integration Points

Attribute parsing and querying is consumed by parser, expansion, linting, rustdoc, deprecation handling, cfg handling, proc-macro dispatch, diagnostics, and pretty printing. `AttributeExt` is implemented for `Attribute` and then forwarded as inherent methods for compatibility. `EarlyParsedAttribute` in `ast.rs` relies on this layer to avoid repeated reparsing of selected attributes.

## Risks

Several paths panic for unexpected doc-comment use, including `get_normal_item`, `unwrap_normal_item`, and token access on doc comments. Meta parsing is intentionally permissive enough for built-in attribute needs but does not replace full parser validation; failures often return `None` because parse errors are reported elsewhere. `AttrIdGenerator` asserts before `u32::MAX`, so extremely pathological attribute counts would abort. Replacing attribute args is documented as specialized and can invalidate token/semantic consistency if used broadly.

## Test and Build Signals

Important validation comes from attribute parser tests, cfg/cfg_attr tests, rustdoc doc-comment tests, proc-macro token preservation tests, deprecation-note diagnostics, and pretty-printer tests. Build derives and type checking ensure tokenstream conversions and AST constructors remain compatible with current AST definitions.
