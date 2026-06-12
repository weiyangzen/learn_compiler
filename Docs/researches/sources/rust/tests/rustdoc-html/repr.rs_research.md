# Research: sources/rust/tests/rustdoc-html/repr.rs

## Purpose

`sources/rust/tests/rustdoc-html/repr.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `repr` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct ReprDefault
- struct ReprRust
- struct ReprCPubFields
- struct ReprCPrivField
- enum ReprIsize
- enum ReprU32HiddenVariant
- struct ReprAlignHiddenField
- struct ReprSimd

Important crate/item attributes include:
- #![feature(repr_simd)] // only used for the `ReprSimd` test case
- #[repr(Rust)] // omitted
- #[repr(C)] // public
- #[repr(C)] // private...
- #[repr(isize)] // public
- #[repr(u32)] // private...
- #[doc(hidden)]
- #[repr(align(4))] // private...

Representative documentation payload:
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)] Variant(u32),
- #[doc(hidden)]
- #[doc(hidden)]

Compiletest directives are part of the test API:
- //@ has 'repr/struct.ReprDefault.html'
- //@ !has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(Rust)]'
- //@ has 'repr/struct.ReprRust.html'
- //@ !has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(Rust)]'
- //@ has 'repr/struct.ReprCPubFields.html'
- //@ has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(C)]'
- //@ has 'repr/struct.ReprCPrivField.html'
- //@ !has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(C)]'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build: ext-repr.rs
- extern crate ext_repr as ext
- pub use ext::ReprI8

## Integration Points

`sources/rust/tests/rustdoc-html/repr.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/repr.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'repr/struct.ReprDefault.html'
- //@ !has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(Rust)]'
- //@ has 'repr/struct.ReprRust.html'
- //@ !has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(Rust)]'
- //@ has 'repr/struct.ReprCPubFields.html'
- //@ has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(C)]'
- //@ has 'repr/struct.ReprCPrivField.html'
- //@ !has - '//*[@class="rust item-decl"]//*[@class="code-attribute"]' '#[repr(C)]'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
