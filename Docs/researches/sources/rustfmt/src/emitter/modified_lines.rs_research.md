# Research: sources/rustfmt/src/emitter/modified_lines.rs

## Purpose
`modified_lines.rs` emits a compact representation of modified line ranges for internal consumers.

## Important APIs/data structures
`ModifiedLinesEmitter` is a stateless `Emitter`. It relies on `rustfmt_diff::ModifiedLines` to convert mismatches into the output representation.

## Control flow
`emit_formatted_file` computes a zero-context diff, sets `has_diff` based on whether mismatches exist, converts the mismatch vector into `ModifiedLines`, writes it to the output writer, and returns the result.

## Dependencies
The file depends on shared emitter types and `rustfmt_diff::{make_diff, ModifiedLines}`.

## Integration points
This backs `EmitMode::ModifiedLines`, marked in the config options as an internal value. It can be used by tools that need changed line ranges rather than full diffs.

## Risks
The output format is defined outside this file by `ModifiedLines`. Like other diff-based emitters, zero-context line diffing may miss pure line-ending differences. No filename is emitted here, so multi-file use relies on caller framing.

## Test/build signals
There are no inline tests. Tests for `rustfmt_diff::ModifiedLines` and internal emit-mode integration are the relevant validation points.
