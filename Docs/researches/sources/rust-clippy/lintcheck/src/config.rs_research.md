# Research: sources/rust-clippy/lintcheck/src/config.rs

## Purpose
Command-line configuration for lintcheck runs.

## Important APIs/Data Structures
Defines `LintcheckConfig`, `Commands`, and `OutputFormat` with clap-derived parsing. It normalizes lint filters to `clippy::kebab-name`, derives log output paths from the selected source TOML, and chooses a job count based on recursive/fix/perf modes.

## Control Flow
Parsing starts in `LintcheckConfig::new`, then adjusts defaults after clap has applied conflicts, env vars, and subcommand parsing.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: clap::{Parser, Subcommand, ValueEnum}, std::num::NonZero, std::path::PathBuf. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
