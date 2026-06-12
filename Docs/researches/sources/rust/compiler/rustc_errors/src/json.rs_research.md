# Research: sources/rust/compiler/rustc_errors/src/json.rs

## Purpose
This file implements the JSON diagnostic emitter. It converts `DiagInner` diagnostics and related compiler notifications into serializable JSON records while optionally embedding the human-readable rendered diagnostic text.

## Important APIs and data structures
`JsonEmitter` stores the destination writer, optional `SourceMap`, pretty-print flag, UI-testing and source-filter settings, rendered-output mode, color configuration, width, macro-backtrace, tracking, and terminal URL settings. The tagged `EmitTyped` enum covers diagnostic, artifact, section timing, future incompatibility, and unused extern messages. Serializable structs include `Diagnostic`, `DiagnosticSpan`, `DiagnosticSpanLine`, `DiagnosticSpanMacroExpansion`, `DiagnosticCode`, `ArtifactNotification`, `SectionTimestamp`, `FutureBreakageItem`, `FutureIncompatReport`, and `UnusedExterns`.

## Control flow
Trait methods convert each event into an `EmitTyped` value and write one JSON object plus newline via `emit`. `Diagnostic::from_errors_diagnostic` formats the main message, serializes the error code or lint name, lowers spans and children, adds suggestions as help children, optionally inserts track-diagnostics information, then invokes `AnnotateSnippetEmitter` into an in-memory buffer to fill `rendered`. Span lowering uses `DiagnosticSpan::from_multispan`, `from_suggestion`, and recursive `from_span_full`, which also follows macro expansion backtraces. `DiagnosticSpanLine::from_span` retrieves source lines only when the source map can provide source and the file is not in an ignored directory.

## Dependencies
The file depends on `serde::Serialize`, `anstream`, `rustc_span` source-map and hygiene data, `rustc_lint_defs::Applicability`, shared emitter configuration, formatting helpers, timing types, and `AnnotateSnippetEmitter` for the rendered field.

## Integration points
`DiagCtxtInner` uses this emitter when JSON output is selected. Cargo, rustdoc doctests, IDEs, and other tools consume the emitted JSON shape. The future-incompat and unused-extern variants are specialized integration points with cargo and lint reporting. Timing events are emitted through `DiagCtxtHandle::emit_timing_section_start/end`.

## Risks
The file states the JSON format is unstable, but downstream tools may still depend on field behavior. Without a source map, spans are forced through a synthetic empty file, so callers must not expect useful location text. Embedded human rendering creates a second rendering path that can panic if the text emitter fails. Byte positions require careful handling of BOM and CRLF normalization, which is covered by tests. Recursive macro expansion serialization can be deep and depends on `Span::macro_backtrace` semantics.

## Test/build signals
`json/tests.rs` validates span positions for empty files, BOMs, LF/CRLF newlines, and spans around CRLF boundaries. Additional signal comes from cargo/rustdoc consumers and compiler UI tests using JSON output. Build signal covers serde field compatibility and the `AnnotateSnippetEmitter` integration.
