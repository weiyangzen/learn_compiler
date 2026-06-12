# Research: sources/rust/tests/rustdoc-ui/intra-doc/unused-extern-crate.rs

## Purpose
This source is a intra-doc link resolution test focused on unused extern crate. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct ArrayZip`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[zip]`.
Representative first code token: `pub struct ArrayZip;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct ArrayZip`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags: --extern zip=whatever.rlib`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: --extern zip=whatever.rlib`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 5 lines, giving a compact UI-test surface for golden-output review.
