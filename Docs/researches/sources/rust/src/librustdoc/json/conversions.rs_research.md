# Research: sources/rust/src/librustdoc/json/conversions.rs

## Purpose

This file converts rustdoc's internal `clean` data structures and selected rustc compiler types into the public `rustdoc_json_types` schema. It is the main schema boundary between rustdoc internals and serialized JSON output.

## Important APIs and Data Structures

- `JsonRenderer::convert_item` builds a `rustdoc_json_types::Item` from a `clean::Item`, including docs, links, attributes, visibility, deprecation, span, and an `ItemEnum`.
- `FromClean<T>` and `IntoJson<T>` provide a local conversion framework with blanket impls for `Box`, `Option`, `Vec`, and `ThinVec`.
- `from_clean_item` maps each `clean::ItemKind` to the corresponding JSON `ItemEnum`.
- Numerous `FromClean` impls cover spans, visibility, deprecation, generic args/params, constants, constraints, structs, unions, functions, traits, impls, enums, variants, imports, proc macros, aliases, bounds, types, paths, terms, and ABI/header details.
- `maybe_from_hir_attr`, `repr_attr`, `other_attr`, and `target` convert attributes and target feature metadata.

## Control Flow

Conversion begins in `convert_item`. It collects intra-doc links from the cache, gathers non-doc attributes, asks the item for span/visibility/deprecation, filters keywords and attributes out of JSON, and includes only certain stripped modules needed to keep re-exported items reachable. It then delegates to `from_clean_item`, which dispatches by item kind. Nested structures are recursively converted through `IntoJson`; item references are represented as interned JSON IDs through `JsonRenderer`.

## Dependencies

This file depends heavily on `rustdoc_json_types`, `crate::clean`, `JsonRenderer`, `ItemType`, and `UrlFragment`. It also uses rustc HIR attributes, ABI/header types, `TyCtxt`, constant rendering, symbol utilities, and target feature metadata from rustc target/session crates.

## Integration Points

- `json/mod.rs` calls `convert_item` from `JsonRenderer::item`.
- `json/ids.rs` supplies stable JSON IDs for item references generated here.
- `collect_intra_doc_links` provides link fragments consumed by `convert_item`.
- `formats/item_type.rs` supplies item summary kinds for JSON paths.
- External users of rustdoc JSON depend on these conversions as the effective public API.

## Risks

This file is sensitive to schema compatibility and rustc-internal type churn. Many conversions intentionally drop or stringify compiler details, so adding new fields requires choosing whether they are stable enough for JSON. Stripped item handling is subtle: omitting stripped modules can orphan re-exported content, but including too much can expose private or duplicate data. Attribute conversion includes hand-formatted strings for many `doc` subattributes, which can drift from parser behavior.

## Test and Build Signals

`rustdoc-json` tests should catch schema and output regressions. Static size assertions in `json/mod.rs` catch accidental large type growth. Compiler build errors catch missing match arms for changed rustc enums. Target feature and attribute tests are important because they cross compiler/rustdoc boundaries.
