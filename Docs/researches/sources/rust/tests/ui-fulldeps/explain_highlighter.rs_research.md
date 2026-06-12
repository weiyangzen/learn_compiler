# Research: sources/rust/tests/ui-fulldeps/explain_highlighter.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on explain highlighter. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`, `fn baz`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`.
Representative first code token: `use std::io::Write;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`, `fn baz`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `use std::io::Write;`, `extern crate rustc_driver;`, `extern crate rustc_driver_impl;`, `use rustc_driver_impl::highlighter::highlight;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`, `check-run-results`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`. The file has 29 lines, giving a compact UI-test surface for golden-output review.
