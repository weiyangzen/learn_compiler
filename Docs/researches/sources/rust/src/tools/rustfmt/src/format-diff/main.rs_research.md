# Research: sources/rust/src/tools/rustfmt/src/format-diff/main.rs

## Purpose

This file implements the `rustfmt-format-diff` command-line tool. It reads a unified diff from standard input, extracts changed line ranges for Rust files, and invokes `rustfmt --file-lines <json>` so rustfmt formats only touched ranges.

## Important APIs/Data Structures

- `DEFAULT_PATTERN`: defaults filtering to paths ending in `.rs`.
- `Opts`: clap parser with `--skip-prefix/-p` and `--filter/-f`.
- `FormatDiffError`: error enum for option, regex, and IO failures.
- `Range`: serializable `{ file, range: [start, end] }` record compatible with rustfmt's `--file-lines` JSON input.
- `run`: connects diff scanning to rustfmt execution.
- `scan_diff`: parses stdin diff text into a `HashSet<String>` of files and a `Vec<Range>`.
- `run_rustfmt`: resolves the rustfmt executable from `RUSTFMT` or defaults to `rustfmt`, then runs it with the file set and JSON ranges.

## Control Flow

`main` initializes tracing from `RUSTFMT_LOG`, parses CLI options, and calls `run`. On error it prints the error, emits clap help, and exits with status 1.

`scan_diff` builds two regexes: one for `+++` file headers after skipping a configurable number of slash-separated prefixes, and one for hunk headers containing added-line ranges. It keeps `current_file` from the most recent file header, filters it against the configured regex, skips zero-line hunks, and pushes inclusive `[start, end]` ranges.

`run_rustfmt` short-circuits if no files or no ranges were found. Otherwise it serializes ranges to JSON and executes rustfmt with all files, followed by `--file-lines` and the JSON payload. A nonzero rustfmt exit becomes an `io::Error`.

## Dependencies

External dependencies are `clap`, `regex`, `serde`, `serde_json`, `thiserror`, `tracing`, and `tracing_subscriber`. Standard library dependencies cover stdin reading, process execution, environment lookup, and `HashSet`.

## Integration Points

The tool integrates with git or other diff producers through stdin and with rustfmt's file-line formatting mode through the `--file-lines` argument. The `RUSTFMT` environment variable allows tests or wrappers to choose a specific rustfmt binary.

## Risks

- `scan_diff` uses `line.unwrap()`, so stdin read errors panic rather than returning `FormatDiffError::IoError`.
- File extraction uses `\S*`, so paths containing whitespace are not supported.
- The file set is passed as a `HashSet`, so argument order is nondeterministic, though rustfmt behavior should not depend on order.
- The skip-prefix regex assumes a unified diff header shape and may mis-handle unusual prefixes or quoted paths.
- Regex construction for the user filter wraps the input in `^...$`; invalid regexes are reported, but overly broad filters may format unexpected files.

## Test/Build Signals

Tests cover scanning a sample git diff, default and explicit command-line options, unexpected positional/flag handling, duplicate option rejection, and invalid negative prefix parsing. Useful build signals are successful clap derive compilation, serde serialization of `Range`, and integration tests that compare produced `--file-lines` JSON with rustfmt behavior.
