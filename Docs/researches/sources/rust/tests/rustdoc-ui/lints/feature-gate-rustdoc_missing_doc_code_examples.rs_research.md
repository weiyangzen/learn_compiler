# Research: sources/rust/tests/rustdoc-ui/lints/feature-gate-rustdoc_missing_doc_code_examples.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on feature gate rustdoc missing doc code examples.
Key local themes: `rustdoc`, `lint`, `diagnostic`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(unknown_lints)`, `#![allow(rustdoc::missing_doc_code_examples)`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Zdeduplicate-diagnostics=yes`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(unknown_lints)`, `#![allow(rustdoc::missing_doc_code_examples)`. The file has 8 lines, giving a compact UI-test surface for golden-output review.
