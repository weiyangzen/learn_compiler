# Research: sources/rust/src/tools/rustfmt/src/emitter/modified_lines.rs

## Purpose

`emitter/modified_lines.rs` emits the set of line numbers modified by formatting.

## Important APIs and Data Structures

- `ModifiedLinesEmitter` is a zero-field emitter implementing `Emitter`.
- It uses `rustfmt_diff::ModifiedLines` as the displayable output format.

## Control Flow

For each file, the emitter computes a zero-context diff between original and formatted text. It converts the mismatch vector into `ModifiedLines` and writes it to the output writer. `EmitterResult::has_diff` is true when the mismatch vector is non-empty.

## Dependencies

The file depends on the parent emitter API and `rustfmt_diff::{make_diff, ModifiedLines}`.

## Integration Points

This is an internal emit mode used by rustfmt tooling that needs changed-line information rather than rewritten files or full diffs.

## Risks

Like other diff-based emitters, newline-style-only changes may not appear as modified lines if `make_diff` reports no mismatches. The output format is delegated to `ModifiedLines`, so consumers are coupled to that display implementation.

## Test/Build Signals

There are no local tests in this file. Signals should come from `rustfmt_diff::ModifiedLines` tests and integration coverage for `EmitMode::ModifiedLines`.
