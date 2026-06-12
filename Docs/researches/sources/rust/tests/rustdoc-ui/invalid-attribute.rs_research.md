# Research: sources/rust/tests/rustdoc-ui/invalid-attribute.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on invalid attribute. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `mod foo`, `mod foo2`.
Attributes shape the test surface: `#![feature(rustdoc_internals)`, `#[doc(attribute = "foo df")`, `#[doc(attribute = "fooyi")`.
Documented links or markdown references include `[doc(attribute = "foo df")]`, `[doc(attribute = "fooyi")]`.
Representative first code token: `#[doc(attribute = "foo df")] //~ ERROR`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod foo`, `mod foo2`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=2. Crate/item attributes observed include `#![feature(rustdoc_internals)`, `#[doc(attribute = "foo df")`, `#[doc(attribute = "fooyi")`. The file has 10 lines, giving a compact UI-test surface for golden-output review.
