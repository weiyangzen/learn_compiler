# Research: sources/rust-clippy/lintcheck/src/main.rs

## Purpose
Main lintcheck orchestration binary.

## Important APIs/Data Structures
Defines `Crate`, target-directory helpers, Clippy build/run logic, diagnostic normalization, perf-data naming, and the `lintcheck` entry flow.

## Control Flow
Main switches into wrapper mode when `LINTCHECK_SERVER` is present, handles diff/popular subcommands, builds Clippy, reads source crates, constructs lint-level args, prepares crates, runs them with rayon, gathers warnings/ICEs, and writes logs.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: crate::config::{Commands, LintcheckConfig, OutputFormat}, crate::recursive::LintcheckServer, std::env::consts::EXE_SUFFIX, std::io::{self}, std::path::{Path, PathBuf}, std::process::{Command, Stdio}, std::sync::atomic::{AtomicUsize, Ordering}, std::{env, fs}. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
