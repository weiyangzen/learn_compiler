# Research: sources/rust/src/tools/rustfmt/src/emitter/diff.rs

## Purpose

`emitter/diff.rs` implements rustfmt's diff/check output mode.

## Important APIs and Data Structures

- `DiffEmitter` stores a `Config` and implements `Emitter`.
- `DiffEmitter::new` constructs the emitter.
- `emit_formatted_file` returns `EmitterResult { has_diff }` to signal formatting changes.

## Control Flow

For each file, the emitter computes a diff with three lines of context. If mismatches exist, it either prints only the file name when `print_misformatted_file_names` is enabled or delegates to `print_diff` with a filename/line header callback. If line-by-line diffing finds no mismatch but the original and formatted strings differ, it reports an incorrect newline style and marks the file as changed.

## Dependencies

The module depends on the parent emitter API, `Config`, and `rustfmt_diff::{make_diff, print_diff}`.

## Integration Points

This emitter backs `EmitMode::Diff` and `--check`-style workflows where `has_diff` can become a nonzero exit condition. It also supports concise misformatted-filename output for tooling.

## Risks

Newline-only differences require the special fallback because `make_diff` compares line content independent of line endings. `print_diff` writes through its own output path rather than the `output` writer used for filename/newline messages, so consumers must preserve that behavior when redirecting output. Config access inside the emitter marks options as used.

## Test/Build Signals

Tests cover no output for unchanged files, filename-only mode across multiple files, and newline-style-only differences. Full diff formatting is covered by `rustfmt_diff` and integration tests.
