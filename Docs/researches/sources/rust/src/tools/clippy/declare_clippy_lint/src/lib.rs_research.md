# Research: sources/rust/src/tools/clippy/declare_clippy_lint/src/lib.rs

## Purpose
This file provides macros and registration metadata for declaring Clippy lints. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 280 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn insert`, `fn register`, `fn name`, `fn name_lower`, `struct LintListBuilder`, `struct LintInfo`, `enum LintCategory`, `macro declare_clippy_lint_inner`, `macro declare_clippy_lint`. Notable attributes/features include `#![feature(macro_metavar_expr_concat, rustc_private)]`, `#[allow(clippy::enum_glob_use)]`, `#[expect(clippy::missing_panics_doc)]`, `#[clippy::version = $version:literal]`, `#[clippy::version = $version]`.

## Control Flow
control flow is local and declarative, with behavior triggered when the containing test or tool imports this file.

## Dependencies
The file imports `extern crate rustc_lint`, `use rustc_lint::{Lint, LintId, LintStore}`, `use LintCategory::*`.

## Integration Points
Integrated by `clippy_lints` lint declarations and by `clippy-driver` registration through `LintListBuilder`.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from successful compilation of the owning crate and downstream tests that exercise this module.
