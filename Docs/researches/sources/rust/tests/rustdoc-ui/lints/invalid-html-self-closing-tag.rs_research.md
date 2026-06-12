# Research: sources/rust/tests/rustdoc-ui/lints/invalid-html-self-closing-tag.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on invalid html self closing tag. The file contains 19 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `struct A`, `struct B`, `struct C`, `struct D`, `struct E`, `struct F`, `struct G`, `struct H`, `struct I`, `struct J`, `struct K`, `struct L`, plus 7 more items.
Attributes shape the test surface: `#![deny(rustdoc::invalid_html_tags)`.
Representative first code token: `pub struct A;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct A`, `struct B`, `struct C`, `struct D`, `struct E`, `struct F`, `struct G`, `struct H`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::invalid_html_tags)`. The file has 70 lines, giving a compact UI-test surface for golden-output review.
