# Research: sources/rust/tests/rustdoc-html/macro/decl_macro_priv.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/decl_macro_priv.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `decl_macro_priv` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- macro crate_macro
- macro priv_macro

Important crate/item attributes include:
- #![feature(decl_macro)]

Compiletest directives are part of the test API:
- //@ compile-flags: --document-private-items
- //@ has decl_macro_priv/macro.crate_macro.html //pre 'pub(crate) macro crate_macro() {'
- //@ has - //pre '...'
- //@ has - //pre '}'
- //@ has decl_macro_priv/macro.priv_macro.html //pre 'macro priv_macro() {'
- //@ !has - //pre 'pub macro priv_macro() {'
- //@ has - //pre '...'
- //@ has - //pre '}'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/macro/decl_macro_priv.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/decl_macro_priv.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --document-private-items
- //@ has decl_macro_priv/macro.crate_macro.html //pre 'pub(crate) macro crate_macro() {'
- //@ has - //pre '...'
- //@ has - //pre '}'
- //@ has decl_macro_priv/macro.priv_macro.html //pre 'macro priv_macro() {'
- //@ !has - //pre 'pub macro priv_macro() {'
- //@ has - //pre '...'
- //@ has - //pre '}'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
