# Research: sources/rust/tests/ui-fulldeps/empty-struct-braces-derive.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on empty struct braces derive. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `struct S`, `struct Z`, `enum E`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`, `#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Default, Debug, Encodable, Decodable)`, `#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Debug, Encodable, Decodable)`.
Representative first code token: `extern crate rustc_macros;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct S`, `struct Z`, `enum E`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_macros;`, `extern crate rustc_serialize;`, `extern crate rustc_span;`, `extern crate rustc_driver;`, `use rustc_macros::{Decodable, Encodable};`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`, `#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Default, Debug, Encodable, Decodable)`, `#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Debug, Encodable, Decodable)`. The file has 62 lines, giving a compact UI-test surface for golden-output review.
