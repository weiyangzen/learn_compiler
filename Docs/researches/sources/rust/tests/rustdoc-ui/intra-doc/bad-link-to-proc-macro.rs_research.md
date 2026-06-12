# Research: sources/rust/tests/rustdoc-ui/intra-doc/bad-link-to-proc-macro.rs

## Purpose
This source is a intra-doc link resolution test focused on bad link to proc macro. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`, `proc_macro`.

## Important APIs and Data Structures
Primary declared Rust items are `mod m`, `fn m`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#[proc_macro`.
Documented links or markdown references include `[\`m\`]`.
Representative first code token: `extern crate proc_macro;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod m`, `fn m`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags: --crate-type=proc-macro --document-private-items`. Rust dependencies/imports visible in the source include `extern crate proc_macro;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private. Proc-macro expansion crosses crate boundaries and can change spans or hygiene details.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: --crate-type=proc-macro --document-private-items`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#[proc_macro`. The file has 21 lines, giving a compact UI-test surface for golden-output review.
