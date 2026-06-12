# Research: sources/rust/src/tools/clippy/tests/ui-internal/lint_without_lint_pass.rs

## Purpose
This Rust file is a UI test input for Clippy internal lints. It intentionally contains patterns that should be accepted, warned on, or marked unfixable by the internal lint under test. The file has 49 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn name`, `fn get_lints`, `fn main`, `struct Pass`, `struct Pass3`. Notable attributes/features include `#![deny(clippy::lint_without_lint_pass)]`, `#![allow(clippy::missing_clippy_version_attribute)]`, `#![feature(rustc_private)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `extern crate rustc_middle`, `extern crate rustc_session`, `extern crate rustc_lint`, `use rustc_lint::{LintPass, LintVec}`.

## Integration Points
Integrated by Clippy internal-lint UI tests, generally run under the compiletest harness.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from the internal-lints UI test suite, including stderr/reference matching and fixability checks where applicable.
