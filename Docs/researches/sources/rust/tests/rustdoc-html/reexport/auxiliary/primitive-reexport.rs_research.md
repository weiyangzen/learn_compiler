# Research: sources/rust/tests/rustdoc-html/reexport/auxiliary/primitive-reexport.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/auxiliary/primitive-reexport.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `primitive-reexport` case. It is an auxiliary crate or module fixture used by another rustdoc test.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod bar

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ compile-flags: --emit metadata --crate-type lib
- //@ edition: 2018

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use bool
- pub use char as my_char

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/auxiliary/primitive-reexport.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/auxiliary/primitive-reexport.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --emit metadata --crate-type lib
- //@ edition: 2018
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
