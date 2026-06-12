# Research: sources/rust/tests/ui-fulldeps/rustc-dev-remap.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on rustc dev remap.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `struct MyStruct`, `struct NotAValidResultType`, `impl Visitor`, `type Result`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`.
Representative first code token: `extern crate rustc_ast;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct MyStruct`, `struct NotAValidResultType`, `impl Visitor`, `type Result`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_ast;`, `use rustc_ast::visit::Visitor;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `check-fail`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `revisions: only-remap remap-unremap`, `compile-flags: -Z simulate-remapped-rust-src-base=/rustc-dev/xyz`, `[remap-unremap]compile-flags: -Ztranslate-remapped-path-to-local-path=yes`, `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:COL"`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`. The file has 30 lines, giving a compact UI-test surface for golden-output review.
