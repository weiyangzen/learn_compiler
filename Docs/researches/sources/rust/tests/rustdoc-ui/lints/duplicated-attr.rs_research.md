# Research: sources/rust/tests/rustdoc-ui/lints/duplicated-attr.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on duplicated attr.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(invalid_doc_attributes)`, `#![expect(unused_attributes)`, `#![doc(test(no_crate_inject))`.
Documented links or markdown references include `[doc(test(no_crate_inject))]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(invalid_doc_attributes)`, `#![expect(unused_attributes)`, `#![doc(test(no_crate_inject))`. The file has 6 lines, giving a compact UI-test surface for golden-output review.
