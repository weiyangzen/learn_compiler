# Research: sources/rust/tests/ui-fulldeps/internal-lints/lint_pass_impl_without_macro.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on lint pass impl without macro. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`, `impl LintPass`, `fn name`, `fn get_lints`, `macro_rules! custom_lint_pass_macro`, `struct Custom`, `struct Bar`, `impl _lint_pass`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![deny(rustc::lint_pass_impl_without_macro)`.
Representative first code token: `extern crate rustc_middle;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`, `impl LintPass`, `fn name`, `fn get_lints`, `macro_rules! custom_lint_pass_macro`, `struct Custom`, `struct Bar`, `impl _lint_pass`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_middle;`, `extern crate rustc_session;`, `use rustc_session::lint::{LintPass, LintVec, Lint};`, `use rustc_session::{declare_lint, declare_lint_pass, impl_lint_pass};`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`. Expected diagnostic markers: ERROR=2. Crate/item attributes observed include `#![feature(rustc_private)`, `#![deny(rustc::lint_pass_impl_without_macro)`. The file has 54 lines, giving a compact UI-test surface for golden-output review.
