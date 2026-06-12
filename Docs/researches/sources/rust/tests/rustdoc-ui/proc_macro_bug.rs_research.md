# Research: sources/rust/tests/rustdoc-ui/proc_macro_bug.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on proc macro bug.
Key local themes: `rustdoc`, `proc_macro`.

## Important APIs and Data Structures
Primary declared Rust items are `fn a_derive`.
Attributes shape the test surface: `#[proc_macro_derive(DeriveA)`.
Representative first code token: `extern crate proc_macro;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn a_derive`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate proc_macro;`, `use proc_macro::TokenStream;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Proc-macro expansion crosses crate boundaries and can change spans or hygiene details.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[proc_macro_derive(DeriveA)`. The file has 12 lines, giving a compact UI-test surface for golden-output review.
