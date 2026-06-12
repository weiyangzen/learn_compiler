# Research: sources/rust/tests/rustdoc-html/masked.rs

## Purpose

`sources/rust/tests/rustdoc-html/masked.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `masked` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct MyStruct
- impl masked
- fn masked_method
- trait MyTrait
- impl MyTrait for masked

Important crate/item attributes include:
- #![feature(doc_masked)]
- #![crate_name = "foo"]
- #[doc(masked)]

Representative documentation payload:
- #[doc(masked)]

Compiletest directives are part of the test API:
- //@ aux-build:masked.rs
- //@ !hasraw 'search.index/name/*.js' 'masked_method'
- //@ !hasraw 'foo/struct.String.html' 'MaskedTrait'
- //@ !hasraw 'foo/struct.String.html' 'MaskedBlanketTrait'
- //@ !hasraw 'foo/struct.String.html' 'masked_method'
- //@ !hasraw 'foo/trait.Clone.html' 'MaskedStruct'
- //@ !hasraw 'foo/struct.MyStruct.html' 'MaskedTrait'
- //@ !hasraw 'foo/struct.MyStruct.html' 'masked_method'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:masked.rs
- extern crate masked
- pub use std::string::String
- pub use std::clone::Clone

## Integration Points

`sources/rust/tests/rustdoc-html/masked.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/masked.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:masked.rs
- //@ !hasraw 'search.index/name/*.js' 'masked_method'
- //@ !hasraw 'foo/struct.String.html' 'MaskedTrait'
- //@ !hasraw 'foo/struct.String.html' 'MaskedBlanketTrait'
- //@ !hasraw 'foo/struct.String.html' 'masked_method'
- //@ !hasraw 'foo/trait.Clone.html' 'MaskedStruct'
- //@ !hasraw 'foo/struct.MyStruct.html' 'MaskedTrait'
- //@ !hasraw 'foo/struct.MyStruct.html' 'masked_method'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
