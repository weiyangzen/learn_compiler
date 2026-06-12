# Research: sources/rust/tests/rustdoc-ui/lints/invalid-doc-attr-3.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on invalid doc attr 3.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `struct X`.
Attributes shape the test surface: `#![deny(invalid_doc_attributes)`, `#![doc(test(no_crate_inject = 1))`, `#![doc(test(attr = 1))`, `#[doc(hidden = true)`, `#[doc(hidden("or you will be fired"))`, `#[doc(hidden = "handled transparently by codegen")`, `#[doc = 1`.
Documented links or markdown references include `[doc(test(no_crate_inject = 1))]`, `[doc(test(attr = 1))]`, `[doc(hidden = true)]`, `[doc(hidden("or you will be fired"))]`, `[doc(hidden = "handled transparently by codegen")]`, `[doc = 1]`.
Representative first code token: `#[doc(hidden = true)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct X`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(invalid_doc_attributes)`, `#![doc(test(no_crate_inject = 1))`, `#![doc(test(attr = 1))`, `#[doc(hidden = true)`, `#[doc(hidden("or you will be fired"))`, `#[doc(hidden = "handled transparently by codegen")`, `#[doc = 1`. The file has 22 lines, giving a compact UI-test surface for golden-output review.
