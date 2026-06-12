# Research: sources/rust/src/tools/clippy/lintcheck/src/json.rs

## Purpose
This file provides lintcheck JSON diagnostic parsing and diff data model. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 309 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn key`, `fn info_text`, `fn fmt`, `fn new`, `fn output`, `fn load_warnings`, `fn diff`, `fn print_lint_warnings`, `fn print_warnings`, `fn print_changed_diff`, `fn truncate`, `fn print_h3`, and additional helpers.

## Control Flow
control flow is local and declarative, with behavior triggered when the containing test or tool imports this file.

## Dependencies
The file imports `use std::path::{Path, PathBuf}`, `use std::{fmt, fs}`, `use itertools::{EitherOrBoth, Itertools}`, `use serde::{Deserialize, Serialize}`, `use crate::ClippyWarning`, `use diff::Result::{Both, Left, Right}`.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
