# Research: sources/rust/tests/rustdoc-html/reexport/auxiliary/alias-reexport2.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/auxiliary/alias-reexport2.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `alias-reexport2` case. It is an auxiliary crate or module fixture used by another rustdoc test. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn foo
- fn foo2

Important crate/item attributes include:
- #![feature(lazy_type_alias)]

Compiletest directives are part of the test API:
- //@ has 'foo/fn.foo.html'
- //@ has - '//*[@class="docblock item-decl"]' 'pub fn foo() -> Reexported'
- //@ has 'foo/fn.foo2.html'
- //@ has - '//*[@class="docblock item-decl"]' 'pub fn foo2() -> Result<Reexported, ()>'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- extern crate alias_reexport
- pub use alias_reexport::Reexported

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/auxiliary/alias-reexport2.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/auxiliary/alias-reexport2.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/fn.foo.html'
- //@ has - '//*[@class="docblock item-decl"]' 'pub fn foo() -> Reexported'
- //@ has 'foo/fn.foo2.html'
- //@ has - '//*[@class="docblock item-decl"]' 'pub fn foo2() -> Result<Reexported, ()>'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
