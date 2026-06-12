# Research: sources/rust/tests/rustdoc-ui/intra-doc/proc-macro-doc.rs

## Purpose
This source is a intra-doc link resolution test focused on proc macro doc. The file contains 3 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `intra-doc`, `rustdoc`, `proc_macro`.

## Important APIs and Data Structures
Primary declared Rust items are `fn derive_`, `fn attr`, `fn func`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#[proc_macro_derive(F)`, `#[proc_macro_attribute`, `#[proc_macro`.
Documented links or markdown references include `[\`Unpin\`]`, `[\`Vec\`]`, `[\`std::fs::File\`]`.
Representative first code token: `extern crate proc_macro;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn derive_`, `fn attr`, `fn func`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags: --crate-type proc-macro`. Rust dependencies/imports visible in the source include `extern crate proc_macro;`, `use proc_macro::*;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private. Proc-macro expansion crosses crate boundaries and can change spans or hygiene details.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `force-host`, `no-prefer-dynamic`, `compile-flags: --crate-type proc-macro`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#[proc_macro_derive(F)`, `#[proc_macro_attribute`, `#[proc_macro`. The file has 27 lines, giving a compact UI-test surface for golden-output review.
