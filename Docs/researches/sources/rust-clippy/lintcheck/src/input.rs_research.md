# Research: sources/rust-clippy/lintcheck/src/input.rs

## Purpose
Source-list loader and crate preparation layer for lintcheck.

## Important APIs/Data Structures
Defines `SourceList`, `RecursiveOptions`, `TomlCrate`, `CrateWithSource`, and `CrateSource`. It turns TOML entries into crates.io, git, or path sources, builds source links, downloads/extracts archives, clones repos, copies local directories, and removes nested rust-toolchain files.

## Control Flow
Control flow reads TOML, validates mutually exclusive source fields, sorts crate sources, then prepares each source according to its variant.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: std::collections::{HashMap, HashSet}, std::fs::{self}, std::io::{self, ErrorKind}, std::path::{Path, PathBuf}, std::process::Command, std::time::Duration, serde::Deserialize, walkdir::{DirEntry, WalkDir}. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
