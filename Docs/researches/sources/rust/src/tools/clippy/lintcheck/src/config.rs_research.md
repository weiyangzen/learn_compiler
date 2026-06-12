# Research: sources/rust/src/tools/clippy/lintcheck/src/config.rs

## Purpose
This file provides lintcheck command-line configuration and derived output path handling. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 136 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn file_extension`, `fn new`, `struct LintcheckConfig`, `enum Commands`, `enum OutputFormat`. Notable attributes/features include `#[expect(clippy::struct_excessive_bools)]`, `#[clap(long = "filter", value_name = "clippy_lint_name", use_value_delimiter = true)]`.

## Control Flow
command-line parsing builds a config structure before execution branches on flags or subcommands.

## Dependencies
The file imports `use clap::{Parser, Subcommand, ValueEnum}`, `use std::num::NonZero`, `use std::path::PathBuf`.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
