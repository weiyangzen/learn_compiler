# Research: sources/rust/tests/ui-fulldeps/obtain-borrowck.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on obtain borrowck. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The file contains 11 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`, `borrowck`.

## Important APIs and Data Structures
Primary declared Rust items are `fn main`, `struct CompilerCalls`, `impl rustc_driver`, `fn config`, `fn after_analysis`, `fn override_queries`, `fn mir_borrowck`, `fn get_bodies`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[derive(Default)`.
Representative first code token: `extern crate rustc_borrowck;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn main`, `struct CompilerCalls`, `impl rustc_driver`, `fn config`, `fn after_analysis`, `fn override_queries`, `fn mir_borrowck`, `fn get_bodies`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_borrowck;`, `extern crate rustc_data_structures;`, `extern crate rustc_driver;`, `extern crate rustc_hir;`, `extern crate rustc_interface;`, `extern crate rustc_middle;`, `extern crate rustc_session;`, `use std::cell::RefCell;`, plus 4 more. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `edition: 2021`, `run-pass`, `check-run-results`, `run-flags: --sysroot {{sysroot-base}} --edition=2021 {{src-base}}/auxiliary/obtain-borrowck-input.rs`, `ignore-stage1 (requires matching sysroot built with in-tree compiler)`, `ignore-tidy-linelength`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#[derive(Default)`. The file has 164 lines, giving a compact UI-test surface for golden-output review.
