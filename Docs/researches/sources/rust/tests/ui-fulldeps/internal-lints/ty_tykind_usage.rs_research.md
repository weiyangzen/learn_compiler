# Research: sources/rust/tests/ui-fulldeps/internal-lints/ty_tykind_usage.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on ty tykind usage. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn main`, `fn ty_kind`, `fn ir_ty_kind`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[deny(rustc::usage_of_ty_tykind)`.
Representative first code token: `extern crate rustc_middle;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn main`, `fn ty_kind`, `fn ir_ty_kind`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_middle;`, `extern crate rustc_type_ir;`, `use rustc_middle::ty::{self, Ty, TyKind};`, `use rustc_type_ir::{Interner, TyKind as IrTyKind};`. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`. Expected diagnostic markers: ERROR=5. Crate/item attributes observed include `#![feature(rustc_private)`, `#[deny(rustc::usage_of_ty_tykind)`. The file has 31 lines, giving a compact UI-test surface for golden-output review.
