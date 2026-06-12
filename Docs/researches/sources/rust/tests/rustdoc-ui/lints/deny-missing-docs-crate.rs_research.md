# Research: sources/rust/tests/rustdoc-ui/lints/deny-missing-docs-crate.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on deny missing docs crate. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`.
Attributes shape the test surface: `#![deny(missing_docs)`.
Representative first code token: `pub struct Foo; //~ ERROR`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=2. Crate/item attributes observed include `#![deny(missing_docs)`. The file has 3 lines, giving a compact UI-test surface for golden-output review.
