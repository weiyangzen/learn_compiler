# Research: sources/rust/tests/rustdoc-ui/lints/check-fail.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on check fail. The file contains 8 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`, `fn bar`.
Attributes shape the test surface: `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(missing_docs)`, `#![deny(rustdoc::missing_doc_code_examples)`, `#![deny(rustdoc::all)`.
Representative first code token: `pub fn foo() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 4 fenced code block marker(s) for doctest or link processing. The declared items (`fn foo`, `fn bar`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options --check`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(missing_docs)`, `#![deny(rustdoc::missing_doc_code_examples)`, `#![deny(rustdoc::all)`. Documentation contains 4 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 23 lines, giving a compact UI-test surface for golden-output review.
