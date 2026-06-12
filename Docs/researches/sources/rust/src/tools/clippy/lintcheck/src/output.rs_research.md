# Research: sources/rust/src/tools/clippy/lintcheck/src/output.rs

## Purpose
This file provides lintcheck output rendering for text, markdown, and JSON logs. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 262 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn fmt`, `fn from_stderr_and_status`, `fn new`, `fn span`, `fn to_output`, `fn summarize_and_print_changes`, `fn gather_stats`, `fn read_stats_from_file`, `fn print_stats`, `struct RustcIce`, `struct ClippyWarning`, `enum ClippyCheckOutput`.

## Control Flow
control flow is local and declarative, with behavior triggered when the containing test or tool imports this file.

## Dependencies
The file imports `use cargo_metadata::diagnostic::{Diagnostic, DiagnosticSpan}`, `use serde::{Deserialize, Serialize}`, `use std::collections::HashMap`, `use std::fmt::{self, Write as _}`, `use std::fs`, `use std::path::Path`, `use std::process::ExitStatus`, `use crate::config::{LintcheckConfig, OutputFormat}`.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
