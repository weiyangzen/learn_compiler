# Research: sources/rust/tests/rustdoc-html/macro/decl_macro.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/decl_macro.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `decl_macro` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- macro my_macro
- macro my_macro_2
- macro my_macro_multi
- macro by_example_single
- mod a
- mod b
- macro by_example_vis
- mod c

Important crate/item attributes include:
- #![feature(decl_macro)]

Compiletest directives are part of the test API:
- //@ compile-flags: --document-private-items
- //@ has decl_macro/macro.my_macro.html //pre 'pub macro my_macro() {'
- //@ has - //pre '...'
- //@ has - //pre '}'
- //@ has decl_macro/macro.my_macro_2.html //pre 'pub macro my_macro_2($($tok:tt)*) {'
- //@ has - //pre '...'
- //@ has - //pre '}'
- //@ has decl_macro/macro.my_macro_multi.html //pre 'pub macro my_macro_multi {'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/macro/decl_macro.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/decl_macro.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --document-private-items
- //@ has decl_macro/macro.my_macro.html //pre 'pub macro my_macro() {'
- //@ has - //pre '...'
- //@ has - //pre '}'
- //@ has decl_macro/macro.my_macro_2.html //pre 'pub macro my_macro_2($($tok:tt)*) {'
- //@ has - //pre '...'
- //@ has - //pre '}'
- //@ has decl_macro/macro.my_macro_multi.html //pre 'pub macro my_macro_multi {'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
