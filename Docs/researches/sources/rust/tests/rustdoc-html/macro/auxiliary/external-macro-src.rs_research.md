# Research: sources/rust/tests/rustdoc-html/macro/auxiliary/external-macro-src.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/auxiliary/external-macro-src.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `external-macro-src` case. It is an auxiliary crate or module fixture used by another rustdoc test.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Foo
- impl Foo
- fn new

Important crate/item attributes include:
- #![doc(html_root_url = "https://example.com/")]
- #[macro_export]

Compiletest directives are part of the test API:
- //@ compile-flags:--remap-path-prefix={{src-base}}=/does-not-exist

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/macro/auxiliary/external-macro-src.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/auxiliary/external-macro-src.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags:--remap-path-prefix={{src-base}}=/does-not-exist
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
