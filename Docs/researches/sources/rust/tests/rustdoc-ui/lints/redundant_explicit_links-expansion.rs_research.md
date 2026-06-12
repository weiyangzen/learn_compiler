# Research: sources/rust/tests/rustdoc-ui/lints/redundant_explicit_links-expansion.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on redundant explicit links expansion. The file contains 2 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `macro_rules! mac1`, `macro_rules! mac2`, `struct BufferProvider`, `macro_rules! mac3`, `struct Foo`, `struct Bla`, `fn f`.
Attributes shape the test surface: `#![deny(rustdoc::redundant_explicit_links)`, `#[doc = mac1!()`, `#[doc = "provided by a [\`BufferProvider\``, `#[doc = mac3!()`.
Documented links or markdown references include `[doc = mac1!()]`, `[doc = "provided by a [\`BufferProvider\`](crate::BufferProvider)`, `[doc = mac3!()]`, `[\`BufferProvider\`](crate::BufferProvider)`.
Representative first code token: `macro_rules! mac1 {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`macro_rules! mac1`, `macro_rules! mac2`, `struct BufferProvider`, `macro_rules! mac3`, `struct Foo`, `struct Bla`, `fn f`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::redundant_explicit_links)`, `#[doc = mac1!()`, `#[doc = "provided by a [\`BufferProvider\``, `#[doc = mac3!()`. The file has 40 lines, giving a compact UI-test surface for golden-output review.
