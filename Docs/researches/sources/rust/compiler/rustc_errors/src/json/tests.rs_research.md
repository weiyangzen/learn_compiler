# Research: sources/rust/compiler/rustc_errors/src/json/tests.rs

## Purpose
This file contains unit tests for JSON diagnostic span position serialization. It focuses on byte offsets, lines, and columns when source text contains BOMs and different newline encodings.

## Important APIs and data structures
`TestData` and `SpanTestData` deserialize the JSON emitted by `JsonEmitter`. `Shared<T>` wraps an `Arc<Mutex<T>>` and implements `Write` so tests can capture output. `filename` creates a real diagnostic filename through `SourceMap` path mapping. `test_positions` is the common fixture for creating a source map, emitting a span error, deserializing JSON, and comparing the sole span.

## Control flow
Each test calls `test_positions` with source text, a root-context byte span, and the expected serialized span record. The fixture initializes session globals, constructs a `SourceMap`, adds `test.rs`, builds a pretty `JsonEmitter` with short rendered output and no color, emits `span_err("foo")` through `DiagCtxt`, reads the captured bytes, deserializes into `TestData`, and asserts the single span equals expectations.

## Dependencies
The tests depend on the local `json.rs` module, `DiagCtxt`, `rustc_span` source-map/session utilities, `serde::Deserialize`, `serde_json`, and standard synchronized in-memory writing.

## Integration points
These tests directly exercise `JsonEmitter`, `DiagnosticSpan::from_span_full`, `SourceMap` byte-position mapping, and `DiagCtxt` emission. They protect tool-facing JSON fields consumed by external diagnostics consumers.

## Risks
The fixture asserts only the first serialized span and only simple error diagnostics, so it does not cover suggestions, macro expansions, children, or rendered text. Expected byte offsets depend on `SourceMap`'s original-relative byte handling for BOM and CRLF. Any change in JSON envelope shape that removes `spans` from the top-level diagnostic would require updating `TestData`.

## Test/build signals
Tests include `empty`, `bom`, `lf_newlines`, `crlf_newlines`, `crlf_newlines_with_bom`, `span_before_crlf`, `span_on_crlf`, and `span_after_crlf`. They are a focused signal for JSON span coordinate stability across common line-ending edge cases.
