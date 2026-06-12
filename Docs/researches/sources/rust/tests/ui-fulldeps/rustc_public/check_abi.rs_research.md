# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_abi.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on check abi. The file contains 16 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`, `rustc_public`.

## Important APIs and Data Structures
Primary declared Rust items are `fn test_stable_mir`, `fn check_variadic`, `fn check_ignore`, `fn check_primitive`, `fn check_result`, `fn check_niche`, `fn get_item`, `struct AdtDefVisitor`, `impl MirVisitor`, `fn visit_ty`, `fn main`, `fn generate_input`, plus 6 more items.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[macro_use`, `#[derive(Default)`, `#![feature(c_variadic)`, `#![allow(unused_variables)`, `#[repr(C)`.
Documented links or markdown references include `[u8; 0]`.
Representative first code token: `extern crate rustc_driver;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 2 fenced code block marker(s) for doctest or link processing. The declared items (`fn test_stable_mir`, `fn check_variadic`, `fn check_ignore`, `fn check_primitive`, `fn check_result`, `fn check_niche`, `fn get_item`, `struct AdtDefVisitor`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_driver;`, `extern crate rustc_hir;`, `extern crate rustc_interface;`, `extern crate rustc_middle;`, `extern crate rustc_public;`, `use rustc_public::abi::{`, `use rustc_public::mir::MirVisitor;`, `use rustc_public::mir::mono::Instance;`, plus 4 more. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#[macro_use`, `#[derive(Default)`, `#![feature(c_variadic)`, `#![allow(unused_variables)`, `#[repr(C)`. Documentation contains 2 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 223 lines, giving a compact UI-test surface for golden-output review.
