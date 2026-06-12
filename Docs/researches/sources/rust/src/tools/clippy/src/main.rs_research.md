# Research: sources/rust/src/tools/clippy/src/main.rs

## Purpose
This file provides cargo-clippy frontend that launches cargo with clippy-driver as workspace wrapper. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 224 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn show_help`, `fn show_version`, `fn main`, `fn new`, `fn path`, `fn into_std_cmd`, `fn process`, `fn help_message`, `fn fix`, `fn fix_implies_no_deps`, `fn no_deps_not_duplicated_with_fix`, `fn check`, and additional helpers. Notable attributes/features include `#![feature(rustc_private)]`, `#![warn(rust_2018_idioms, unused_lifetimes)]`, `#[cfg(test)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state; test functions or compiletest setup drive assertions rather than exposing a library API; external commands are spawned, so environment variables, paths, and exit statuses govern success.

## Dependencies
The file imports `extern crate rustc_driver`, `use std::env`, `use std::io::Write as _`, `use std::path::PathBuf`, `use std::process::{self, Command, exit}`, `use super::ClippyCmd`.

## Integration Points
Integrated as the `cargo-clippy` executable that prepares cargo environment variables for `clippy-driver`.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; command execution depends on local toolchain paths and environment variables.

## Test/Build Signals
Signals come from successful compilation of the owning crate and downstream tests that exercise this module.
