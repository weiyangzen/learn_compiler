# Research: sources/rust/tests/rustdoc-html/reexport/cfg_doc_reexport.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/cfg_doc_reexport.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `cfg_doc_reexport` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- trait PointeeSized
- trait MetaSized
- trait Sized
- mod imp_priv
- struct BarPriv
- impl BarPriv
- fn test
- mod bar

Important crate/item attributes include:
- #![feature(doc_cfg)]
- #![feature(no_core, lang_items)]
- #![crate_name = "foo"]
- #![no_core]
- #[lang = "pointee_sized"]
- #[lang = "meta_sized"]
- #[lang = "sized"]
- #[doc(cfg(feature = "foobar"))]

Representative documentation payload:
- #[doc(cfg(feature = "foobar"))]
- #[doc(cfg(feature = "foobar"))]
- #[doc(cfg(feature = "bar"))]
- #[doc(cfg(feature = "bar"))]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ has - '//dt/*[@class="stab portability"]' 'foobar'
- //@ has - '//dt/*[@class="stab portability"]' 'bar'
- //@ has 'foo/struct.BarPriv.html'
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \
- //@ has 'foo/bar/struct.Bar.html'
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::imp_priv::*
- pub use bar::Bar

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/cfg_doc_reexport.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/cfg_doc_reexport.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ has - '//dt/*[@class="stab portability"]' 'foobar'
- //@ has - '//dt/*[@class="stab portability"]' 'bar'
- //@ has 'foo/struct.BarPriv.html'
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \
- //@ has 'foo/bar/struct.Bar.html'
- //@ has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
