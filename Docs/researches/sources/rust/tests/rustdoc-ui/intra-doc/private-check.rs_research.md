# Research: sources/rust/tests/rustdoc-ui/intra-doc/private-check.rs

## Purpose
This source is a intra-doc link resolution test focused on private check. The file contains 2 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct X`, `struct Y`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#[doc(hidden)`.
Documented links or markdown references include `[not::exist]`, `[doc(hidden)]`.
Representative first code token: `#[doc(hidden)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct X`, `struct Y`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Zunstable-options --document-private-items`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#[doc(hidden)`. The file has 14 lines, giving a compact UI-test surface for golden-output review.
