# Research: sources/rust/tests/rustdoc-html/source-code-pages/auxiliary/src-links-external.rs

## Purpose

`sources/rust/tests/rustdoc-html/source-code-pages/auxiliary/src-links-external.rs` is a Rust rustdoc HTML test fixture for source code page rendering, centered on the `src-links-external` case. It is an auxiliary crate or module fixture used by another rustdoc test.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Foo

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for source code page rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/source-code-pages/auxiliary/src-links-external.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/source-code-pages/auxiliary/src-links-external.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is source code page rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a source code page rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

The main signal is successful inclusion in the rustdoc-html compiletest suite. A passing run means the fixture documents without unexpected diagnostics and any implicit generated-page expectations still hold.
