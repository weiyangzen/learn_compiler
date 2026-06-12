# Research: sources/rust/tests/ui-fulldeps/deriving-hygiene.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on deriving hygiene. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`, `fn main`.
Attributes shape the test surface: `#![allow(non_upper_case_globals)`, `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`, `#[allow(dead_code)`, `#[derive(Ord, Eq, PartialOrd, PartialEq, Debug, Decodable, Encodable, Hash)`.
Representative first code token: `extern crate rustc_macros;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_macros;`, `extern crate rustc_serialize;`, `extern crate rustc_span;`, `use rustc_macros::{Decodable, Encodable};`, `extern crate rustc_driver;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![allow(non_upper_case_globals)`, `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`, `#[allow(dead_code)`, `#[derive(Ord, Eq, PartialOrd, PartialEq, Debug, Decodable, Encodable, Hash)`. The file has 27 lines, giving a compact UI-test surface for golden-output review.
