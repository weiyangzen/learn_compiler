# Research: sources/rust/src/tools/clippy/lintcheck/src/main.rs

## Purpose
This file provides lintcheck executable orchestration for downloading, running, and diffing lint results. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 527 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn target_dir`, `fn lintcheck_sources`, `fn run_clippy_lints`, `fn normalize_diag`, `fn build_clippy`, `fn main`, `fn lintcheck`, `fn get_perf_data_filename`, `fn clippy_project_root`, `fn shared_target_dir`, `fn lintcheck_test`, `struct Crate`, and additional helpers. Notable attributes/features include `#![feature(iter_collect_into)]`, `#![warn(`, `#![allow(`, `#[expect(clippy::too_many_lines)]`, `#[expect(clippy::too_many_lines)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state; test functions or compiletest setup drive assertions rather than exposing a library API; external commands are spawned, so environment variables, paths, and exit statuses govern success.

## Dependencies
The file imports `use crate::config::{Commands, LintcheckConfig, OutputFormat}`, `use crate::recursive::LintcheckServer`, `use std::env::consts::EXE_SUFFIX`, `use std::io::{self}`, `use std::path::{Path, PathBuf}`, `use std::process::{Command, Stdio}`, `use std::sync::atomic::{AtomicUsize, Ordering}`, `use std::{env, fs}`, among others.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; command execution depends on local toolchain paths and environment variables.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
