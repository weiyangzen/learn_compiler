# Research: sources/rust/src/tools/clippy/tests/ui-internal/collapsible_span_lint_calls.rs

## Purpose
This Rust file is a UI test input for Clippy internal lints. It intentionally contains patterns that should be accepted, warned on, or marked unfixable by the internal lint under test. The file has 100 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn check_expr`, `fn main`. Notable attributes/features include `#![deny(clippy::collapsible_span_lint_calls)]`, `#![allow(clippy::missing_clippy_version_attribute)]`, `#![feature(rustc_private)]`, `#[expect(clippy::disallowed_names)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `extern crate clippy_utils`, `extern crate rustc_ast`, `extern crate rustc_errors`, `extern crate rustc_lint`, `extern crate rustc_session`, `extern crate rustc_span`, `use clippy_utils::diagnostics::{span_lint_and_help, span_lint_and_note, span_lint_and_sugg, span_lint_and_then}`, `use rustc_ast::ast::Expr`, among others.

## Integration Points
Integrated by Clippy internal-lint UI tests, generally run under the compiletest harness.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from the internal-lints UI test suite, including stderr/reference matching and fixability checks where applicable.
