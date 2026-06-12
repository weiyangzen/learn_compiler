# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/span_map.rs

## Purpose

This file provides the span-map abstraction for both real files and macro expansion files. It converts syntax text ranges into stable `span::Span` values and exposes tracked queries for real-file span maps and expansion span maps.

## Important APIs/Data Structures

- `ExpansionSpanMap` aliases `span::SpanMap`.
- `SpanMap<'db>` is an enum over `ExpansionSpanMap` and `RealSpanMap`.
- `SpanMap::span_for_range` converts a syntax range into a span for either real or macro files.
- `SpanMap::new` selects the proper span map for a `HirFileId`.
- `real_span_map` is a tracked query that builds a `RealSpanMap` for an editioned file.
- `expansion_span_map` returns the span map from a parsed macro expansion.

## Control Flow

For expansion files, `SpanMap::span_for_range` currently returns the span at the range start. For real files, it delegates to `RealSpanMap::span_for_range`. `SpanMap::new` dispatches on `HirFileId`: real files use `db.real_span_map`, macro files use `db.parse_macro_expansion(m).value.1`.

`real_span_map` parses the file, starts with a root anchor at offset zero, then adds anchors for top-level items. It also descends into extern blocks, impls, modules, and traits without attributes to add associated or nested item anchors. These anchors are fed to `RealSpanMap::from_file` along with the span file ID and source end offset.

## Dependencies

The file depends on `span::{Span, RealSpanMap, SpanMap}`, `syntax` AST and text ranges, local `HirFileId`, `MacroCallId`, and `ExpandDatabase`. It implements `syntax_bridge::SpanMapper` for integration with syntax-to-token-tree conversion.

## Integration Points

Span maps are used throughout macro expansion, proc-macro invocation, diagnostics, and expansion-to-source navigation. `ExpansionInfo` in `lib.rs` consumes both the expansion span map and the invocation argument span map to map ranges up and down the macro stack.

## Risks

Expansion range mapping by start offset is acknowledged as incomplete for multi-token ranges whose endpoints may have different spans. Real-file anchors improve incrementality but can limit proc-macro `Span::join` when spans cross anchor boundaries. The code avoids adding inner anchors inside attributed items because proc macros need joinable spans there, so anchor placement is a careful tradeoff between incrementality and span behavior.

## Test/Build Signals

Signals include span mapping tests, proc-macro span/join tests, diagnostics that point into macro-expanded code, and semantic highlighting performance over macro-heavy files. Build coverage verifies tracked query signatures and syntax-bridge mapper compatibility.
