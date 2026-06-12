# Research: sources/rust/tests/rustdoc-ui/lints/diagnostic-width.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on diagnostic width. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`, `diagnostic`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`.
Attributes shape the test surface: `#![deny(rustdoc::bare_urls)`.
Representative first code token: `pub struct Foo; //~^ ERROR`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: --diagnostic-width=10`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::bare_urls)`. The file has 5 lines, giving a compact UI-test surface for golden-output review.
