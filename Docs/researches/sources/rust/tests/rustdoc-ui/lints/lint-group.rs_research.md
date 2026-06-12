# Research: sources/rust/tests/rustdoc-ui/lints/lint-group.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on lint group. The file contains 17 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `doctest`, `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn link_error`, `fn no_doctest`, `fn private_doctest`, `fn c`.
Attributes shape the test surface: `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(rustdoc::missing_doc_code_examples)`, `#![deny(rustdoc::all)`.
Documented links or markdown references include `[error]`.
Representative first code token: `pub fn link_error() {} //~^^^^^ ERROR unresolved link to \`error\``.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 6 fenced code block marker(s) for doctest or link processing. The declared items (`fn link_error`, `fn no_doctest`, `fn private_doctest`, `fn c`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(rustdoc::missing_doc_code_examples)`, `#![deny(rustdoc::all)`. Documentation contains 6 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 32 lines, giving a compact UI-test surface for golden-output review.
