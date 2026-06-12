# Research: sources/rust/tests/ui-fulldeps/internal-lints/rustc_pass_by_value.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on rustc pass by value. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn ty_by_ref`, `fn ty_multi_ref`, `trait T`, `fn ty_by_ref_in_trait`, `fn ty_multi_ref_in_trait`, `struct Foo`, `impl T`, `impl Foo`, `fn ty_by_ref_assoc`, `fn ty_multi_ref_assoc`, `enum CustomEnum`, `impl CustomEnum`, plus 8 more items.
Attributes shape the test surface: `#![feature(rustc_attrs)`, `#![feature(rustc_private)`, `#![deny(rustc::disallowed_pass_by_ref)`, `#![allow(unused)`, `#[rustc_pass_by_value`.
Representative first code token: `extern crate rustc_middle;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn ty_by_ref`, `fn ty_multi_ref`, `trait T`, `fn ty_by_ref_in_trait`, `fn ty_multi_ref_in_trait`, `struct Foo`, `impl T`, `impl Foo`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_middle;`, `use rustc_middle::ty::{Ty, TyCtxt};`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`, `ignore-stage1 (this can be removed when nightly goes to 1.96)`. Expected diagnostic markers: ERROR=13. Crate/item attributes observed include `#![feature(rustc_attrs)`, `#![feature(rustc_private)`, `#![deny(rustc::disallowed_pass_by_ref)`, `#![allow(unused)`, `#[rustc_pass_by_value`. The file has 118 lines, giving a compact UI-test surface for golden-output review.
