# Research: sources/rust/tests/ui-fulldeps/internal-lints/direct-use-of-rustc-type-ir.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on direct use of rustc type ir.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![deny(rustc::direct_use_of_rustc_type_ir)`.
Representative first code token: `extern crate rustc_middle;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_middle;`, `extern crate rustc_type_ir;`, `use rustc_middle::ty::*; // OK, we have to accept rustc_middle::ty::*`, `use rustc_type_ir::*;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`, `ignore-stage1`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#![deny(rustc::direct_use_of_rustc_type_ir)`. The file has 26 lines, giving a compact UI-test surface for golden-output review.
