# Research: sources/rust/tests/rustdoc-ui/lints/invalid-html-tags.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on invalid html tags. The file contains 126 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`, `fn bar`, `fn a`, `fn b`, `fn c`, `fn d`, `fn e`, `fn f`, `fn g`, `fn h`, `fn i`, `fn j`, plus 16 more items.
Attributes shape the test surface: `#![deny(rustdoc::invalid_html_tags)`.
Representative first code token: `pub fn foo() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 6 fenced code block marker(s) for doctest or link processing. The declared items (`fn foo`, `fn bar`, `fn a`, `fn b`, `fn c`, `fn d`, `fn e`, `fn f`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::invalid_html_tags)`. Documentation contains 6 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 213 lines, giving a compact UI-test surface for golden-output review.
