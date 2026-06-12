# Research: sources/rust/tests/ui-fulldeps/internal-lints/span_use_eq_ctxt.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on span use eq ctxt. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn f`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![deny(rustc::span_use_eq_ctxt)`, `#![crate_type = "lib"`.
Representative first code token: `extern crate rustc_span;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn f`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_span;`, `use rustc_span::Span;`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`. Expected diagnostic markers: ERROR=1. Crate/item attributes observed include `#![feature(rustc_private)`, `#![deny(rustc::span_use_eq_ctxt)`, `#![crate_type = "lib"`. The file has 13 lines, giving a compact UI-test surface for golden-output review.
