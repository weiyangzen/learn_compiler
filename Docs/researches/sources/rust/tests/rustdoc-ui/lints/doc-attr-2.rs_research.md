# Research: sources/rust/tests/rustdoc-ui/lints/doc-attr-2.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on doc attr 2.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`, `fn bar`.
Attributes shape the test surface: `#![deny(invalid_doc_attributes)`, `#![doc(as_ptr)`, `#[doc(as_ptr)`, `#[doc(foo::bar, crate::bar::baz = "bye")`.
Documented links or markdown references include `[doc(as_ptr)]`, `[doc(foo::bar, crate::bar::baz = "bye")]`.
Representative first code token: `#[doc(as_ptr)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`, `fn bar`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(invalid_doc_attributes)`, `#![doc(as_ptr)`, `#[doc(as_ptr)`, `#[doc(foo::bar, crate::bar::baz = "bye")`. The file has 12 lines, giving a compact UI-test surface for golden-output review.
