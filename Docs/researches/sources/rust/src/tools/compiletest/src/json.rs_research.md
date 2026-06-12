# Research: sources/rust/src/tools/compiletest/src/json.rs

## Purpose

`json.rs` parses rustc JSON diagnostic output into compiletest's `Error` model and extracts rendered diagnostic text for stderr comparison.

## Important APIs and Data Structures

- Deserialization structs model compiler diagnostics, spans, macro expansions, diagnostic codes, artifact notifications, unused extern notifications, and future incompatibility reports.
- `rustfix_diagnostics_only()` filters output to JSON diagnostic lines useful for rustfix.
- `extract_rendered()` converts compiler JSON output into rendered human-readable output while preserving non-JSON lines.
- `parse_output()` returns actual `Error` values for comparison.
- `push_actual_errors()` recursively flattens diagnostics and children.

## Control Flow

`parse_output()` tries to deserialize each line as a diagnostic; failures become raw output errors. Diagnostics select primary spans in the test file, inherit parent spans for subdiagnostics, split multiline messages into multiple `Error` records, append diagnostic codes, add suggestions, macro backtrace notes, labels, and children.

`extract_rendered()` recognizes diagnostics and future incompatibility reports, ignores artifact and unused extern notifications, and preserves unknown JSON or plain text as output.

## Dependencies

The module depends on `serde::Deserialize`, `serde_json`, `regex`, `OnceLock`, path normalization, and `errors::{Error, ErrorKind}`.

## Integration Points

UI runtest code uses this file to compare actual rustc diagnostics against annotations loaded by `errors.rs`. Rustfix support uses the diagnostic-only filter.

## Risks

Span matching compares paths with `Path::new`, so filename normalization matters. Macro expansion handling chooses the deepest callsite in the test file. Summary messages without spans may not require annotations if they match the abort/warnings regex. Unknown JSON lines are preserved in rendered output but become raw errors in parsed output.

## Test and Build Signals

Signals are UI tests with JSON error format matching expected annotations, rustfix tests seeing only diagnostic JSON, macro expansion diagnostics pointing at callsites, and future incompatibility reports rendering predictably.
