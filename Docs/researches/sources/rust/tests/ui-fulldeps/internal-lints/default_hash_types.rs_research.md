# Research: sources/rust/tests/ui-fulldeps/internal-lints/default_hash_types.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on default hash types.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `mod foo`, `struct HashMap`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![deny(rustc::default_hash_types)`.
Representative first code token: `extern crate rustc_data_structures;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod foo`, `struct HashMap`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_data_structures;`, `use rustc_data_structures::fx::{FxHashMap, FxHashSet};`, `use std::collections::{HashMap, HashSet};`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#![deny(rustc::default_hash_types)`. The file has 29 lines, giving a compact UI-test surface for golden-output review.
