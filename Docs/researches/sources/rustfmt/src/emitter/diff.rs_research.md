# Research: sources/rustfmt/src/emitter/diff.rs

## Purpose
`diff.rs` emits human-readable formatting diffs and supports check-style behavior where any diff can be surfaced to callers through `EmitterResult`.

## Important APIs/data structures
`DiffEmitter` stores a `Config`. `DiffEmitter::new` constructs it. The `Emitter` implementation computes mismatches and returns `EmitterResult { has_diff }`.

## Control flow
`emit_formatted_file` computes a diff with three lines of context. If mismatches exist and `print_misformatted_file_names` is enabled, it writes just the filename. Otherwise it calls `print_diff` with a per-line header closure. If `make_diff` reports no mismatches but the raw strings differ, it reports incorrect newline style and returns `has_diff = true`.

## Dependencies
The file depends on shared emitter types, `Config`, and `rustfmt_diff::{make_diff, print_diff}`.

## Integration points
This emitter backs `EmitMode::Diff` and `--check`-style workflows. It consumes color and verbosity-like behavior indirectly through `print_diff` and the config.

## Risks
`print_diff` writes through its own output path rather than the `output` writer passed to the emitter, while filename-only and newline-style messages use `output`. This split matters for tests and embedding. Newline-style-only changes require the explicit fallback because line-based diffing ignores line-ending differences.

## Test/build signals
Inline tests verify no output for unchanged files, filename-only output when configured, and detection of newline-style-only differences.
