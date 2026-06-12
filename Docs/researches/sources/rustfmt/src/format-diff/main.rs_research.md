# Research: sources/rustfmt/src/format-diff/main.rs

## Purpose

This binary formats only changed line ranges from a unified diff, similar to `clang-format-diff`. It reads diff text from stdin, extracts Rust files and added-line ranges, then invokes `rustfmt --file-lines <json>` on the affected files.

## Important APIs and Data Structures

- `DEFAULT_PATTERN` is the default file filter and matches Rust source paths.
- `FormatDiffError` wraps option, regex, and I/O failures through `thiserror`.
- `Opts` is a `clap::Parser` configuration with `skip_prefix` and `filter`.
- `Range` serializes as the JSON structure accepted by rustfmt's `--file-lines` flag.
- `run`, `scan_diff`, and `run_rustfmt` are the main processing APIs.

## Control Flow

`main` initializes tracing from `RUSTFMT_LOG`, parses CLI options, calls `run`, prints help on error, and exits nonzero. `run` scans stdin and delegates to `run_rustfmt`. `scan_diff` builds two regexes: one for `+++` file headers after the requested path prefix stripping, and one for hunk headers with added-line starts/counts. Matching files are filtered by the configured regex, zero-length hunks are skipped, and each range is collected as `[start, end]`.

`run_rustfmt` returns early if no files or ranges were found. Otherwise it JSON-serializes the ranges, resolves the formatter executable from `RUSTFMT` or defaults to `rustfmt`, and executes it with all selected files plus `--file-lines`.

## Dependencies

The binary depends on `clap`, `regex`, `serde`, `serde_json`, `thiserror`, `tracing`, and `tracing_subscriber`, plus standard I/O, environment, process, and collection APIs.

## Integration Points

The key integration point is rustfmt's `--file-lines` contract. The JSON emitted by `Range` must match rustfmt's expected shape, and the paths collected from the diff must refer to files reachable from the process working directory. The `RUSTFMT` environment variable allows callers to use a local or custom rustfmt binary.

## Risks

The diff parser is intentionally regex-based and assumes unified diff headers with `+++` and hunk lines. It unwraps line reads and numeric parses inside `scan_diff`, so malformed input can panic rather than return a structured error. File filtering is user-supplied regex text, which is validated but may surprise callers if the pattern anchors differently than expected. Passing a `HashSet` of files to the process gives no stable file argument ordering.

## Test and Build Signals

The file contains a `scan_simple_git_diff` test using an included diff fixture and CLI parsing tests for default, valid, and invalid arguments. `#![deny(warnings)]` makes compiler warnings fail the binary build. Runtime success depends on being able to execute the selected rustfmt binary and on rustfmt accepting the generated `--file-lines` JSON.
