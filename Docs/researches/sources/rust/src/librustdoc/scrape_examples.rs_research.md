# Research: sources/rust/src/librustdoc/scrape_examples.rs

## Purpose
This module analyzes a crate to find function and method call sites that can be rendered as examples in generated documentation, and serializes those locations for later loading.

## Important APIs/Data Structures
`ScrapeExamplesOptions` parses CLI options. `SyntaxRange`, `CallLocation`, and `CallData` are encodable records for source spans and per-file example metadata. `AllCallLocations` maps function `DefPathHash` to per-file `CallData`. `FindCalls` is a HIR visitor that discovers call sites.

## Control Flow
Option parsing requires `--scrape-examples-output-path` and `--scrape-examples-target-crate` together, and also for `--scrape-tests`. `run` initializes an HTML render context with shared emission disabled, resolves target crate numbers, visits all item-like HIR nodes, sorts locations by byte position, and encodes results to the configured file. `FindCalls::visit_expr` handles function calls and method calls, skips invalid typeck contexts, duplicate identifier spans, macro expansions, non-containing spans, non-target crates, and files that cannot be linked.

## Dependencies
The module depends on rustc HIR/typeck/source-map APIs, rustc serialization, rustdoc HTML render `Context`, clean/render config/cache types, filesystem access, and tracing.

## Integration Points
Produced call-location files can be loaded by `load_call_locations` and merged into rustdoc rendering. `href_from_span` links examples back to generated source pages.

## Risks
Span hygiene is critical; macro or malformed spans are skipped to avoid misleading examples. Typeck errors abort scraping. Canonical paths and source URL generation can fail in non-file-backed sources.

## Test/Build Signals
No local tests are present. Signals are compile coverage and rustdoc run-make/integration tests for scrape-example behavior.
