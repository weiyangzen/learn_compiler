# Research: sources/rust/tests/rustdoc-ui/intra-doc/macro-rules-error.rs

## Purpose
This source is a intra-doc link resolution test focused on macro rules error. The file contains 3 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `mod no_escape`, `macro_rules! before_but_limited_to_module`, `fn check`, `macro_rules! after`, `macro_rules! str`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[before_but_limited_to_module]`, `[after]`, `[str]`.
Representative first code token: `mod no_escape {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod no_escape`, `macro_rules! before_but_limited_to_module`, `fn check`, `macro_rules! after`, `macro_rules! str`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: --document-private-items`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 26 lines, giving a compact UI-test surface for golden-output review.
