# Research: sources/rust/tests/rustdoc-ui/lints/doc-spotlight.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on doc spotlight.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `trait MyTrait`.
Attributes shape the test surface: `#![feature(doc_notable_trait)`, `#![deny(invalid_doc_attributes)`, `#[doc(spotlight)`.
Documented links or markdown references include `[doc(spotlight)]`.
Representative first code token: `#[doc(spotlight)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`trait MyTrait`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-rustfix`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(doc_notable_trait)`, `#![deny(invalid_doc_attributes)`, `#[doc(spotlight)`. The file has 7 lines, giving a compact UI-test surface for golden-output review.
