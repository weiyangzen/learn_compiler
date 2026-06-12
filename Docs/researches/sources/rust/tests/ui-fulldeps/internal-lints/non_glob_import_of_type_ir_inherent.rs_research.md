# Research: sources/rust/tests/ui-fulldeps/internal-lints/non_glob_import_of_type_ir_inherent.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on non glob import of type ir inherent. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustc_private`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `mod ok`, `fn usage`, `mod direct`, `mod indirect0`, `fn usage0`, `fn usage1`, `mod indirect1`, `fn main`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#![deny(rustc::non_glob_import_of_type_ir_inherent)`.
Representative first code token: `extern crate rustc_type_ir;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod ok`, `fn usage`, `mod direct`, `mod indirect0`, `fn usage0`, `fn usage1`, `mod indirect1`, `fn main`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_type_ir;`, `use rustc_type_ir::inherent::*; // OK`, `use rustc_type_ir::inherent::{}; // OK`, `use rustc_type_ir::inherent::{*}; // OK`, `use rustc_type_ir::inherent::Predicate; //~ ERROR non-glob import of \`rustc_type_ir::inherent\``, `use rustc_type_ir::inherent::{AdtDef, Ty};`, `use rustc_type_ir::inherent::ParamEnv as _; //~ ERROR non-glob import of \`rustc_type_ir::inherent\``, `use rustc_type_ir::inherent; //~ ERROR non-glob import of \`rustc_type_ir::inherent\``, plus 4 more. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options`. Expected diagnostic markers: ERROR=7. Crate/item attributes observed include `#![feature(rustc_private)`, `#![deny(rustc::non_glob_import_of_type_ir_inherent)`. The file has 37 lines, giving a compact UI-test surface for golden-output review.
