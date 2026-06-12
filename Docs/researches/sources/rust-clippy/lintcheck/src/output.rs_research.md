# Research: sources/rust-clippy/lintcheck/src/output.rs

## Purpose
Text and markdown output formatting for lintcheck results.

## Important APIs/Data Structures
Defines `ClippyCheckOutput`, `RustcIce`, `ClippyWarning`, and functions for rendering warnings, gathering stats, reading previous stats, and printing count changes.

## Control Flow
Diagnostics are filtered to Clippy warnings, ANSI escapes are stripped, primary spans produce source URLs, reports are sorted, stats are appended, and previous logs are compared for changed counts.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: cargo_metadata::diagnostic::{Diagnostic, DiagnosticSpan}, serde::{Deserialize, Serialize}, std::collections::HashMap, std::fmt::{self, Write as _}, std::fs, std::path::Path, std::process::ExitStatus, crate::config::{LintcheckConfig, OutputFormat}. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
