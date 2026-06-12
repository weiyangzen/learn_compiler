# Research: sources/rust/tests/ui-fulldeps/internal-lints/must_match_exhaustively.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on must match exhaustively.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `enum Foo`, `fn foo`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![feature(rustc_attrs)`, `#![deny(rustc::rustc_must_match_exhaustively)`, `#[rustc_must_match_exhaustively`, `#[derive(Copy, Clone)`.
Representative first code token: `#[rustc_must_match_exhaustively]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`enum Foo`, `fn foo`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`, `ignore-stage1`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#![feature(rustc_attrs)`, `#![deny(rustc::rustc_must_match_exhaustively)`, `#[rustc_must_match_exhaustively`, `#[derive(Copy, Clone)`. The file has 51 lines, giving a compact UI-test surface for golden-output review.
