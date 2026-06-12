# Research: sources/rust/tests/ui-fulldeps/mod_dir_path_canonicalized.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on mod dir path canonicalized. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `mod gravy`, `fn main`, `fn parse`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`, `#[path = "mod_dir_simple/test.rs"`.
Representative first code token: `extern crate rustc_ast;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod gravy`, `fn main`, `fn parse`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_ast;`, `extern crate rustc_parse;`, `extern crate rustc_session;`, `extern crate rustc_span;`, `extern crate rustc_driver;`, `use rustc_parse::{lexer::StripTokens, new_parser_from_file, unwrap_or_emit_fatal};`, `use rustc_session::parse::ParseSess;`, `use std::path::Path;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`, `ignore-cross-compile`, `ignore-remote`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`, `#[path = "mod_dir_simple/test.rs"`. The file has 43 lines, giving a compact UI-test surface for golden-output review.
