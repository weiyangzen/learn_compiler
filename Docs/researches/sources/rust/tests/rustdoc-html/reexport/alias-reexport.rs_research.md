# Research: sources/rust/tests/rustdoc-html/reexport/alias-reexport.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/alias-reexport.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `alias-reexport` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(lazy_type_alias)]
- #![allow(incomplete_features)]
- #[doc(inline)]

Representative documentation payload:
- #[doc(inline)]

Compiletest directives are part of the test API:
- //@ aux-build:alias-reexport.rs
- //@ aux-build:alias-reexport2.rs
- //@ has 'foo/reexport/fn.foo.html'
- //@ has - '//*[@class="rust item-decl"]' 'pub fn foo() -> Reexported'
- //@ has 'foo/reexport/fn.foo2.html'
- //@ has - '//*[@class="rust item-decl"]' 'pub fn foo2() -> Result<Reexported, ()>'
- //@ has 'foo/reexport/type.Reexported.html'
- //@ has - '//*[@class="rust item-decl"]' 'pub type Reexported = u8;'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:alias-reexport.rs
- //@ aux-build:alias-reexport2.rs
- extern crate alias_reexport2
- pub use alias_reexport2 as reexport

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/alias-reexport.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/alias-reexport.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:alias-reexport.rs
- //@ aux-build:alias-reexport2.rs
- //@ has 'foo/reexport/fn.foo.html'
- //@ has - '//*[@class="rust item-decl"]' 'pub fn foo() -> Reexported'
- //@ has 'foo/reexport/fn.foo2.html'
- //@ has - '//*[@class="rust item-decl"]' 'pub fn foo2() -> Result<Reexported, ()>'
- //@ has 'foo/reexport/type.Reexported.html'
- //@ has - '//*[@class="rust item-decl"]' 'pub type Reexported = u8;'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
