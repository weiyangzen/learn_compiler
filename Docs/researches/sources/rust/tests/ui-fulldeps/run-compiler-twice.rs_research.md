# Research: sources/rust/tests/ui-fulldeps/run-compiler-twice.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on run compiler twice. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn main`, `fn compile`.
Attributes shape the test surface: `#![feature(rustc_private)`.
Representative first code token: `extern crate rustc_driver;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn main`, `fn compile`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_driver;`, `extern crate rustc_interface;`, `extern crate rustc_session;`, `extern crate rustc_span;`, `use std::path::{Path, PathBuf};`, `use rustc_interface::{Linker, interface};`, `use rustc_session::config::{Input, Options, OutFileName, OutputType, OutputTypes, Sysroot};`, `use rustc_span::FileName;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `edition: 2021`, `run-pass`, `run-flags: {{sysroot-base}} {{target-linker}}`, `ignore-stage1 (requires matching sysroot built with in-tree compiler)`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`. The file has 85 lines, giving a compact UI-test surface for golden-output review.
