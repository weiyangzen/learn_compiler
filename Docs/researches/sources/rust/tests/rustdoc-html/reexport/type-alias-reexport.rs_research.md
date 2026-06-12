# Research: sources/rust/tests/rustdoc-html/reexport/type-alias-reexport.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/type-alias-reexport.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `type-alias-reexport` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod inner
- type One
- type Two

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(doc_cfg)]
- #[cfg(feature = "foo")]
- #[doc(cfg(feature = "foo"))]

Representative documentation payload:
- #[doc(cfg(feature = "foo"))]

Compiletest directives are part of the test API:
- //@ compile-flags: --cfg feature="foo"
- //@ has 'foo/index.html'
- //@ count - '//*[@class="item-table"]/dt' 2
- //@ count - '//*[@class="item-table"]/dt/*[@class="stab portability"]' 2
- //@ has 'foo/type.One.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' 'foo'
- //@ has 'foo/type.Two.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use self::inner::{One, Two}

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/type-alias-reexport.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/type-alias-reexport.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --cfg feature="foo"
- //@ has 'foo/index.html'
- //@ count - '//*[@class="item-table"]/dt' 2
- //@ count - '//*[@class="item-table"]/dt/*[@class="stab portability"]' 2
- //@ has 'foo/type.One.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' 'foo'
- //@ has 'foo/type.Two.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
