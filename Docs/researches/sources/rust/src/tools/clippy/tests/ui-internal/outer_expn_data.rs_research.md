# Research: sources/rust/src/tools/clippy/tests/ui-internal/outer_expn_data.rs

## Purpose
This Rust file is a UI test input for Clippy internal lints. It intentionally contains patterns that should be accepted, warned on, or marked unfixable by the internal lint under test. The file has 28 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn check_expr`, `fn main`. Notable attributes/features include `#![deny(clippy::outer_expn_expn_data)]`, `#![allow(clippy::missing_clippy_version_attribute)]`, `#![feature(rustc_private)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `extern crate rustc_hir`, `extern crate rustc_lint`, `extern crate rustc_middle`, `extern crate rustc_session`, `use rustc_hir::Expr`, `use rustc_lint::{LateContext, LateLintPass}`.

## Integration Points
Integrated by Clippy internal-lint UI tests, generally run under the compiletest harness.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from the internal-lints UI test suite, including stderr/reference matching and fixability checks where applicable.
