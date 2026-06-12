# Research: sources/rust/tests/ui-fulldeps/internal-lints/query_stability.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on query stability.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn main`, `fn hide_into_iter`, `fn take`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![deny(rustc::potential_query_instability)`.
Representative first code token: `extern crate rustc_data_structures;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn main`, `fn hide_into_iter`, `fn take`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_data_structures;`, `use rustc_data_structures::fx::{FxHashMap, FxHashSet};`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`, `ignore-stage1`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#![deny(rustc::potential_query_instability)`. The file has 50 lines, giving a compact UI-test surface for golden-output review.
