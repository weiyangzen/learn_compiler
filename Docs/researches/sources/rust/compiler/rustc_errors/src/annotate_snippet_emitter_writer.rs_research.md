# Research: sources/rust/compiler/rustc_errors/src/annotate_snippet_emitter_writer.rs

## Purpose
This file implements the `AnnotateSnippetEmitter`, the human-readable diagnostic backend that renders `DiagInner` values through the external `annotate-snippets` crate. It is the modern equivalent of rustc's hand-built text emitter: it formats diagnostic titles, source snippets, labels, child notes, macro-origin context, and code suggestions into terminal-oriented reports, then writes them to a synchronized destination.

## Important APIs and data structures
The central type is `AnnotateSnippetEmitter`, a configurable `Emitter` implementation with destination, optional `SourceMap`, UI-testing mode, ignored source directories, width, macro-backtrace, tracking, terminal URL, and ASCII/Unicode theme settings. `annotation_level_for_level` maps rustc `Level` values onto `annotate_snippets::Level` values. Internal `Annotation` records pair an `AnnotationKind`, `Span`, and optional formatted label. `collect_annotations` groups `MultiSpan` labels by `SourceFile`, and `shrink_file` turns a group of spans into the smallest whole-line source window suitable for a rendered `Snippet`.

## Control flow
`emit_diagnostic` optionally injects a `-Ztrack-diagnostics` note, converts one simple suggestion into an inline primary-span label via `primary_span_formatted`, adjusts macro spans/backtraces through shared `Emitter` helpers, and delegates to `emit_messages_default`. `emit_messages_default` builds a top-level `Group` title, handles diagnostics without a source map, collects primary annotations, emits child subdiagnostics as either extra messages or separate groups, and finally renders suggestions as `Patch` snippets. Suggestions are validated for span accessibility, same-file bounds, disjointness, source availability, and no-op replacements before display. The rendered string is written through `emit_to_destination`, which acquires the crate global lock, writes a trailing blank line except for short/failure-note output, and flushes.

## Dependencies
The emitter depends directly on `annotate_snippets` for `Renderer`, `Group`, `Snippet`, `Patch`, `Origin`, and annotation levels; `anstream` for color choice; `rustc_span` for `SourceMap`, `SourceFile`, `FileName`, `Span`, and byte positions; and `rustc_error_messages` for diagnostic argument and span-label formatting. It uses shared helpers from `emitter.rs` for macro span repair, source suppression, whitespace normalization, suggestion limits, and confusing replacement detection.

## Integration points
`DiagCtxtInner` calls this implementation through the `Emitter` trait when configured for human-readable output, and `JsonEmitter` also uses it to populate the JSON `rendered` field. The builder setters allow session configuration to pass UI-testing, width, source filtering, macro-backtrace, tracking, terminal URL, and theme options. Error codes can become clickable documentation IDs when terminal URLs are enabled.

## Risks
Most correctness risk is around span handling. Suggestions from macros or external files can have invalid spans, overlapping spans, cross-file parts, unavailable source, or no-op replacements; the emitter filters many of these but still relies on debug assertions for disjoint parts. `shrink_file` refuses cross-file windows, so macro-generated spans can lose snippet output. The attribute-suggestion indentation special case mutates spans and snippets and is intentionally described as a hack, making it sensitive to source-map behavior. Output stability also depends on terminal width, UI-testing line anonymization, and `annotate-snippets` rendering changes.

## Test/build signals
This file has no local unit tests, so signal comes from compiler UI tests that compare human diagnostics and from JSON tests that indirectly exercise rendered output through `JsonEmitter`. Build coverage requires `annotate-snippets`, `anstream`, `rustc_span`, and `rustc_error_messages` APIs to remain compatible. The use of deterministic width in UI-testing mode is a key golden-output stabilizer.
