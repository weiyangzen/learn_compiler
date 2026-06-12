# Research: sources/rust-clippy/lintcheck/src/json.rs

## Purpose
JSON output and diff support for lintcheck warning logs.

## Important APIs/Data Structures
Defines serialized `LintJson`, summary row/table structures, `output`, `diff`, and helpers for grouping added/removed/changed warning records.

## Control Flow
Output converts `ClippyWarning` records to stable sorted JSON; diff loads two logs, merge-joins by lint/file key, groups by lint, optionally writes a summary JSON file, and prints markdown details.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: std::path::{Path, PathBuf}, std::{fmt, fs}, itertools::{EitherOrBoth, Itertools}, serde::{Deserialize, Serialize}, crate::ClippyWarning. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
