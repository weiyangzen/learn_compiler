# Research: sources/rust/src/tools/clippy/tests/ui-internal/disallow_span_lint.rs

## Purpose
This Rust file is a UI test input for Clippy internal lints. It intentionally contains patterns that should be accepted, warned on, or marked unfixable by the internal lint under test. The file has 37 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn a`, `fn b`, `fn main`. Notable attributes/features include `#![feature(rustc_private)]`, `#![deny(clippy::disallowed_methods)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `extern crate rustc_errors`, `extern crate rustc_hir`, `extern crate rustc_lint`, `extern crate rustc_middle`, `use rustc_errors::{DiagDecorator, DiagMessage, MultiSpan}`, `use rustc_hir::hir_id::HirId`, `use rustc_lint::{Lint, LintContext}`, `use rustc_middle::ty::TyCtxt`.

## Integration Points
Integrated by Clippy internal-lint UI tests, generally run under the compiletest harness.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from the internal-lints UI test suite, including stderr/reference matching and fixability checks where applicable.
