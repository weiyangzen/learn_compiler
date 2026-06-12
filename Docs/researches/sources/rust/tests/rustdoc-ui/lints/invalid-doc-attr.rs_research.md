# Research: sources/rust/tests/rustdoc-ui/lints/invalid-doc-attr.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on invalid doc attr.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`, `mod bar`, `fn baz`, `struct Masked`.
Attributes shape the test surface: `#![deny(invalid_doc_attributes)`, `#![crate_type = "lib"`, `#![feature(doc_masked)`, `#![doc(masked)`, `#[doc(inline)`, `#[doc(no_inline)`, `#[doc(masked)`.
Documented links or markdown references include `[doc(masked)]`, `[doc(inline)]`, `[doc(no_inline)]`.
Representative first code token: `#[doc(inline)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`, `mod bar`, `fn baz`, `struct Masked`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
Rust dependencies/imports visible in the source include `pub use bar::baz;`, `pub extern crate self as reexport;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(invalid_doc_attributes)`, `#![crate_type = "lib"`, `#![feature(doc_masked)`, `#![doc(masked)`, `#[doc(inline)`, `#[doc(no_inline)`, `#[doc(masked)`. The file has 30 lines, giving a compact UI-test surface for golden-output review.
