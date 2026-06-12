# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_attribute.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on check attribute. The file contains 6 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`, `rustc_public`.

## Important APIs and Data Structures
Primary declared Rust items are `fn test_stable_mir`, `fn test_tool`, `fn get_item`, `fn main`, `fn generate_input`, `fn builtins_fn`, `struct Foo`, `fn do_not_format`, `fn complex_fn`, `fn many_attrs`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[macro_use`, `#![crate_type = "lib"`, `#[inline`, `#[deprecated(since = "5.2.0")`, `#![allow(unused_variables)`, `#[derive(Debug, Clone, Copy)`, `#[rustfmt::skip`, `#[clippy::cyclomatic_complexity = "100"`, `#[allow(unused_variables)`, plus 2 more attributes.
Representative first code token: `extern crate rustc_hir;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn test_stable_mir`, `fn test_tool`, `fn get_item`, `fn main`, `fn generate_input`, `fn builtins_fn`, `struct Foo`, `fn do_not_format`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_hir;`, `extern crate rustc_middle;`, `extern crate rustc_driver;`, `extern crate rustc_interface;`, `extern crate rustc_public;`, `use rustc_public::{CrateDef, CrateItems};`, `use std::io::Write;`, `use std::ops::ControlFlow;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#[macro_use`, `#![crate_type = "lib"`, `#[inline`, `#[deprecated(since = "5.2.0")`, `#![allow(unused_variables)`, `#[derive(Debug, Clone, Copy)`, `#[rustfmt::skip`, plus 4 more. The file has 110 lines, giving a compact UI-test surface for golden-output review.
