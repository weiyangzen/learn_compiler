# Research: sources/rustfmt/src/emitter/json.rs

## Purpose
`json.rs` emits formatting mismatches as a JSON array suitable for machine consumption.

## Important APIs/data structures
`JsonEmitter` accumulates `MismatchedFile` records until footer emission. `MismatchedFile` stores a file name and `MismatchedBlock` entries. Each block records original and expected line ranges plus the original and expected text for that mismatch.

## Control flow
`emit_formatted_file` computes a zero-context diff. If mismatches exist, `add_misformatted_file` converts each `Mismatch` into a `MismatchedBlock` by accumulating `DiffLine::Resulting` into `original` and `DiffLine::Expected` into `expected`, while ignoring context. It updates end-line counters as lines are accumulated. `emit_footer` serializes the full accumulated vector and writes a trailing newline.

## Dependencies
The file depends on shared emitter types, `rustfmt_diff::{make_diff, Mismatch, DiffLine}`, serde `Serialize`, and `serde_json::to_writer`.

## Integration points
This emitter backs `EmitMode::Json`. Consumers can process all file mismatches after the final footer. It uses `FileName` display strings for JSON names.

## Risks
State is held until `emit_footer`; forgetting to call footer produces no JSON. Newline-style-only differences may not be represented because `make_diff` is line-based and there is no raw-string fallback here. Each accumulated line gets a trailing `\n` in the JSON text fields, which consumers must expect.

## Test/build signals
Inline tests cover line range calculations for split lines, ignoring context lines, empty-array output for no diffs, multiple mismatches in one file, and valid JSON for multiple files.
