# Research: sources/rust/src/tools/rustfmt/src/emitter/json.rs

## Purpose

`emitter/json.rs` accumulates formatting mismatches and emits them as a JSON array.

## Important APIs and Data Structures

- `JsonEmitter` stores `mismatched_files` across all formatted files.
- `MismatchedFile` serializes a filename and a list of mismatch blocks.
- `MismatchedBlock` serializes original/expected line ranges plus original and expected text.
- `add_misformatted_file` converts `rustfmt_diff::Mismatch` values into JSON-friendly structures.

## Control Flow

Each file is diffed with zero context. Files with no diff do not affect the accumulator. For each mismatch, the emitter walks diff lines, accumulating `Resulting` lines into `original` and `Expected` lines into `expected`, while ignoring context. It tracks begin and end lines independently for original and expected output. The footer serializes the complete vector and writes a trailing newline.

## Dependencies

The module depends on the parent emitter API, `rustfmt_diff::{make_diff, Mismatch, DiffLine}`, `serde::Serialize`, and `serde_json::to_writer`.

## Integration Points

This backs `EmitMode::Json` for editor and tooling integrations that need structured formatting diagnostics. The delayed footer write means callers must call `emit_footer` to produce any JSON output, including the empty `[]` case.

## Risks

All mismatches are held in memory until footer emission. Line-range calculations depend on `DiffLine` ordering and counters; off-by-one errors would break consumers. Newline-only differences that do not produce `make_diff` mismatches are not specially handled here, unlike `DiffEmitter`.

## Test/Build Signals

Unit tests cover single-line splits, ignored context lines, empty output, multi-block output, and multiple files. Integration signals include valid JSON, stable field names, correct line numbers, and empty-array output for clean formatting.
