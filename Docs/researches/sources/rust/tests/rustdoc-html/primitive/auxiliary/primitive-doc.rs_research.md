# Research: sources/rust/tests/rustdoc-html/primitive/auxiliary/primitive-doc.rs

## Purpose

`sources/rust/tests/rustdoc-html/primitive/auxiliary/primitive-doc.rs` is a Rust rustdoc HTML test fixture for primitive documentation, centered on the `primitive-doc` case. It is an auxiliary crate or module fixture used by another rustdoc test. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod usize

Important crate/item attributes include:
- #![feature(rustc_attrs)]
- #![feature(no_core)]
- #![no_core]
- #[rustc_doc_primitive = "usize"]

Representative documentation payload:
- This is the built-in type `usize`.

Compiletest directives are part of the test API:
- //@ compile-flags: --crate-type lib
- //@ edition: 2018

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for primitive documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/primitive/auxiliary/primitive-doc.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/primitive/auxiliary/primitive-doc.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is primitive documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a primitive documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --crate-type lib
- //@ edition: 2018
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
