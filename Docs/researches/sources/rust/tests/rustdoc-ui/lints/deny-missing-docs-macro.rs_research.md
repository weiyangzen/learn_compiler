# Research: sources/rust/tests/rustdoc-ui/lints/deny-missing-docs-macro.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on deny missing docs macro. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `macro_rules! foo`.
Attributes shape the test surface: `#![deny(missing_docs)`, `#[macro_export`.
Representative first code token: `#[macro_export]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`macro_rules! foo`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=1. Crate/item attributes observed include `#![deny(missing_docs)`, `#[macro_export`. The file has 8 lines, giving a compact UI-test surface for golden-output review.
