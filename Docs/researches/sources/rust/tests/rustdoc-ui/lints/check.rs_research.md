# Research: sources/rust/tests/rustdoc-ui/lints/check.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on check. Expected annotations cover WARN diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`, `macro_rules! bar`.
Attributes shape the test surface: `#![feature(rustdoc_missing_doc_code_examples)`, `#![feature(decl_macro)`, `#![warn(missing_docs)`, `#![warn(rustdoc::missing_doc_code_examples)`, `#![warn(rustdoc::all)`, `#[macro_export`.
Representative first code token: `pub fn foo() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`, `macro_rules! bar`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `compile-flags: -Z unstable-options --check`, `normalize-stderr: "nightly|beta|1\.[0-9][0-9]\.[0-9]" -> "$$CHANNEL"`. Expected diagnostic markers: WARN=1. Crate/item attributes observed include `#![feature(rustdoc_missing_doc_code_examples)`, `#![feature(decl_macro)`, `#![warn(missing_docs)`, `#![warn(rustdoc::missing_doc_code_examples)`, `#![warn(rustdoc::all)`, `#[macro_export`. The file has 26 lines, giving a compact UI-test surface for golden-output review.
