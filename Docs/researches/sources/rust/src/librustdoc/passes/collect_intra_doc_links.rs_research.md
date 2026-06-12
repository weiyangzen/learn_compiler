# Research: sources/rust/src/librustdoc/passes/collect_intra_doc_links.rs

## Purpose

This module implements intra-doc link collection and resolution for rustdoc, following RFC 1946. It scans doc comments and deprecation notes, resolves links against rustc's doc-link resolution data plus rustdoc-specific fallbacks, stores successful links in the cache, and emits diagnostics for broken, private, ambiguous, malformed, or mis-disambiguated links.

## Important APIs and Data Structures

- `COLLECT_INTRA_DOC_LINKS` is the pass descriptor, while `collect_intra_doc_links` returns both the crate and a `LinkCollector`.
- `Res` represents either a compiler definition or a primitive type.
- `UrlFragment` identifies either an item fragment or a user-written anchor.
- `ResolutionInfo` caches resolution attempts by item, module, disambiguator, path, and fragment.
- `DiagnosticInfo` and `OwnedDiagnosticInfo` preserve source context for immediate and delayed diagnostics.
- `LinkCollector` owns mutable `DocContext`, a `visited_links` cache, and delayed `ambiguous_links`.
- `PreprocessingInfo`, `PreprocessedMarkdownLink`, `Disambiguator`, and `Suggestion` model link preprocessing and diagnostic fixes.

## Control Flow

`LinkCollector::visit_item` calls `resolve_links` for each item. `resolve_links` skips private docs when appropriate, resolves each doc-string chunk in the lexical module where it was written, and also checks deprecated notes. Markdown links are preprocessed to strip backticks, parse anchors and disambiguators, reject URL-like or malformed links, strip generics, and produce a path plus optional fragment. `resolve_link` then uses cached resolution when possible, dispatches by disambiguator/namespace, and stores successful `ItemLink`s in `cache.intra_doc_links`.

The resolver first asks rustc's `doc_link_resolutions`, with special support for `Self` and primitives. If a full path does not resolve, it tries associated items, primitive inherent items, ADT variants/fields, trait-associated items from impls in scope, and enum struct variant fields. Ambiguities can be delayed until cache population can filter stripped items. Diagnostics are emitted through helpers for broken links, private links, invalid anchors, malformed generics, ambiguity, and namespace mismatches.

## Dependencies

This file depends on rustc resolver support in `rustc_resolve::rustdoc`, pulldown-cmark link types, rustc HIR definitions/namespaces/attributes, `TyCtxt`, type system APIs, lint diagnostics, source spans, and rustdoc modules `clean`, `core::DocContext`, `html::markdown`, `lint`, and `visit`.

## Integration Points

- Successful links populate `DocContext.cache.intra_doc_links`, consumed by HTML and JSON rendering.
- `lint.rs` declares `BROKEN_INTRA_DOC_LINKS` and `PRIVATE_INTRA_DOC_LINKS`.
- Rustc resolver preprocessing must stay synchronized with `preprocess_link`.
- `json/conversions.rs` turns `ItemLink` entries into JSON link maps.
- Cache path population interacts with delayed ambiguity resolution.

## Risks

This is a high-risk compatibility surface: link syntax, disambiguators, and diagnostics are user-facing. The preprocessing function explicitly must match rustc resolver preprocessing. Resolution has many special cases for primitives, aliases, `Self`, proc macros, trait derives, hidden/private items, and associated items; changing precedence can alter existing links. Some limitations are acknowledged, such as incomplete blanket impl handling and unsupported fully qualified generic syntax.

## Test and Build Signals

Rustdoc UI tests for intra-doc links are essential: broken/private links, ambiguity, disambiguator suggestions, anchors, generics, primitive links, `Self`, associated items, proc macros, derives, reexports, deprecated notes, and private-item behavior. Build failures catch rustc API drift, but many regressions are semantic and need output/diagnostic tests.
