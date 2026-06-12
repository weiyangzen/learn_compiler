# Research: sources/rust/compiler/rustc_resolve/src/rustdoc.rs

## Purpose

`rustdoc.rs` contains compiler-side helpers shared by rustdoc, clippy, and resolver doc-link processing. It extracts doc comments into structured fragments, normalizes indentation, prepares grouped markdown for intra-doc link resolution, preprocesses likely links, strips generic arguments from link paths, exposes markdown parser options, and maps markdown byte ranges back to source spans.

## Important APIs and Data Structures

- `DocFragment` stores a doc fragment span, optional source item `DefId`, interned doc text, fragment kind, computed indentation, and whether the fragment originated from macro expansion.
- `MalformedGenerics` classifies failures while stripping generic arguments from link paths.
- `unindent_doc_fragments` computes common indentation for sugared and raw doc fragments.
- `add_doc_fragment` appends a fragment to the final markdown using the computed indent.
- `attrs_to_doc_fragments` splits attributes into doc fragments and non-doc attributes, beautifies doc strings, preserves raw value spans, and then unindents.
- `prepare_to_doc_link_resolution` groups markdown by the item/module `DefId` used as the doc-link resolution scope.
- `strip_generics_from_path`, `may_be_doc_link`, and `attrs_to_preprocessed_links` implement simplified rustdoc-compatible link preprocessing.
- `source_span_for_markdown_range` and `source_span_for_markdown_range_inner` map parsed markdown ranges back to source spans and macro-expansion flags.

## Control Flow

Attribute processing starts with `attrs_to_doc_fragments`, which reads `#[doc]` data through `AttributeExt`, beautifies comment text, chooses the correct span for sugared versus raw forms, builds `DocFragment`s, and calls `unindent_doc_fragments`. Later, `prepare_to_doc_link_resolution` concatenates fragments by `item_id`, preserving a final newline so early and late link resolution see the same text.

Link discovery builds markdown with `attrs_to_preprocessed_links`, appends deprecation notes from non-doc attributes, parses the markdown with `pulldown_cmark`, and for supported link kinds records both display text and destination. `preprocess_link` removes backticks, anchors, explicit rustdoc disambiguators, callable/type suffixes, trailing bang markers, whitespace, and generic arguments when possible.

Span recovery first handles a single raw fragment whose source snippet exactly matches markdown. For mixed/raw fragments it searches for a unique substring match in one fragment. For all-sugared docs, it aligns markdown lines with source comment lines and computes an `InnerSpan` offset inside the fragment span.

## Dependencies

The file depends on `pulldown_cmark` for markdown parsing, `itertools` for deterministic reference-definition ordering, `rustc_ast` attribute and doc-fragment APIs, `rustc_span` spans/symbols/source maps, `rustc_middle::ty::TyCtxt`, `rustc_data_structures` maps and unordered sets, and `thin_vec` for non-doc attribute returns.

## Integration Points

The resolver uses prepared doc fragments and preprocessed links to populate doc-link resolution data. Rustdoc relies on the same markdown preprocessing contract, and comments state that `preprocess_link` must stay synchronized with rustdoc's corresponding preprocessing. Clippy can use source-span mapping for diagnostics that point into markdown. The test module validates span behavior for raw doc strings.

## Risks

Doc span recovery is heuristic and byte-based; escapes, duplicated substrings, mixed fragments, and UTF-8 can produce ambiguity or wrong offsets if assumptions change. `preprocess_link` is intentionally simplified but must remain at least as inclusive as rustdoc's link extraction. Generic stripping rejects unsupported fully-qualified syntax and malformed angle brackets, so changes can affect diagnostics and link resolution coverage. Raw doc spans carry adjusted syntax contexts because the original context may be lost later.

## Test and Build Signals

Useful test signals include rustdoc link-resolution tests, clippy/rustdoc diagnostics that point into docs, and unit tests in `rustdoc/tests.rs` for byte spans. Build signals include successful compilation with the `pulldown_cmark` API and no regressions in doctest failure line numbers, intra-doc link discovery, or `#[doc = include_str!(...)]` span mapping.
