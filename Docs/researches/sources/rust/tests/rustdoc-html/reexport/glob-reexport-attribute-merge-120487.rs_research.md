# Research: sources/rust/tests/rustdoc-html/reexport/glob-reexport-attribute-merge-120487.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/glob-reexport-attribute-merge-120487.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `glob-reexport-attribute-merge-120487` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod a
- struct Test1
- mod b
- struct Test2

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(doc_cfg)]
- #[doc(cfg(not(feature = "a")))]
- #[cfg(not(feature = "a"))]
- #[doc(cfg(not(feature = "a")))]
- #[cfg(not(feature = "a"))]

Representative documentation payload:
- #[doc(cfg(not(feature = "a")))]
- #[doc(cfg(not(feature = "a")))]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ count - '//*[@class="item-table"]/dt' 2
- //@ count - '//*[@class="item-table"]/dt/*[@class="stab portability"]' 1
- //@ has 'foo/struct.Test1.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-info"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]' 'Available on non-crate feature a only.'
- //@ has 'foo/struct.Test2.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-info"]' 0

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use a::*
- pub use b::Test2

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/glob-reexport-attribute-merge-120487.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/glob-reexport-attribute-merge-120487.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ count - '//*[@class="item-table"]/dt' 2
- //@ count - '//*[@class="item-table"]/dt/*[@class="stab portability"]' 1
- //@ has 'foo/struct.Test1.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-info"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]' 'Available on non-crate feature a only.'
- //@ has 'foo/struct.Test2.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-info"]' 0
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
