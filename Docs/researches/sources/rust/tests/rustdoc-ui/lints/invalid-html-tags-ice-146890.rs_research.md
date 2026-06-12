# Research: sources/rust/tests/rustdoc-ui/lints/invalid-html-tags-ice-146890.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on invalid html tags ice 146890. The file contains 16 documentation-comment lines, so rustdoc parsing of comments is central to the case. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`.
Attributes shape the test surface: `#[deny(rustdoc::invalid_html_tags)`.
Representative first code token: `#[deny(rustdoc::invalid_html_tags)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[deny(rustdoc::invalid_html_tags)`. The file has 25 lines, giving a compact UI-test surface for golden-output review.
