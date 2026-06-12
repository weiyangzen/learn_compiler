# Research: sources/rust/tests/rustdoc-ui/lints/no-crate-level-doc-lint.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on no crate level doc lint. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`.
Attributes shape the test surface: `#![deny(rustdoc::missing_crate_level_docs)`.
Representative first code token: `pub fn foo() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change.

## Test and Build Signals
Compiletest/rustdoc directives include `normalize-stderr: "nightly|beta|1\.[0-9][0-9]\.[0-9]" -> "$$CHANNEL"`. Expected diagnostic markers: ERROR=1. Crate/item attributes observed include `#![deny(rustdoc::missing_crate_level_docs)`. The file has 5 lines, giving a compact UI-test surface for golden-output review.
