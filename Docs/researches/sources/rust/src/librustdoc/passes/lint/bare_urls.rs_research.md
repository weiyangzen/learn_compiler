# Research: sources/rust/src/librustdoc/passes/lint/bare_urls.rs

## Purpose
This rustdoc lint detects raw `http://` and `https://` URLs in documentation text that Markdown will not automatically turn into links. It reports `BARE_URLS` and suggests automatic-link syntax with angle brackets.

## Important APIs/Data Structures
The entry point is `visit_item(cx, item, hir_id, dox)`. `URL_REGEX` is a lazily compiled `regex::Regex` matching full URLs with a domain and optional path/query fragment. `find_raw_urls` receives markdown text plus the pulldown-cmark byte range and reports each match through a callback.

## Control Flow
`visit_item` creates a pulldown-cmark parser with `main_body_opts()` and offset ranges. It scans `Event::Text` only, skipping over code blocks and links by consuming events until the matching end tag. For each raw URL, `find_raw_urls` converts local text offsets into documentation-wide byte ranges, expands `[url]` to cover brackets when applicable, and invokes the diagnostic callback.

## Dependencies
The file depends on `pulldown_cmark` events, `source_span_for_markdown_range` for doc-comment spans, rustc lint diagnostics, `crate::clean::Item`, `DocContext`, and rustdoc markdown options.

## Integration Points
It is called from the rustdoc lint pass machinery for each item with doc text. Diagnostics attach to the original markdown span when possible and fall back to the item attribute span for synthetic or hard-to-map docs.

## Risks
The URL regex is intentionally limited to full URLs; non-HTTP schemes or unusual domains will be ignored. Byte-range logic must remain valid for UTF-8 and parser offsets. Skipping link/code events relies on tag discriminants matching start and end variants.

## Test/Build Signals
No local unit tests are defined in this file. Build coverage comes from compiling rustdoc, and behavioral coverage is expected through rustdoc UI lint tests for `BARE_URLS`.
