# Research: sources/rust/tests/rustdoc-html/intra-doc/prim-self.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/prim-self.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `prim-self` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- impl usize
- fn f
- const MAX
- type ME
- mod usize
- struct S
- impl S
- fn f

Important crate/item attributes include:
- #![deny(rustdoc::broken_intra_doc_links)]
- #![rustc_coherence_is_core]
- #![allow(incomplete_features)] // inherent_associated_types
- #![feature(rustc_attrs)]
- #![feature(no_core)]
- #![feature(rustdoc_internals)]
- #![feature(inherent_associated_types)]
- #![feature(lang_items)]

Representative documentation payload:
- [Self::f]
- [Self::MAX]
- Some docs
- 10 and 2^32 are basically the same.
- [Self::ME]
- This has some docs.
- [S::f]
- [Self::f]

Compiletest directives are part of the test API:
- //@ has prim_self/primitive.usize.html
- //@ has - '//a[@href="primitive.usize.html#method.f"]' 'Self::f'
- //@ has - '//a[@href="primitive.usize.html#associatedconstant.MAX"]' 'Self::MAX'
- //@ has - '//a[@href="primitive.usize.html#associatedtype.ME"]' 'Self::ME'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/prim-self.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/prim-self.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has prim_self/primitive.usize.html
- //@ has - '//a[@href="primitive.usize.html#method.f"]' 'Self::f'
- //@ has - '//a[@href="primitive.usize.html#associatedconstant.MAX"]' 'Self::MAX'
- //@ has - '//a[@href="primitive.usize.html#associatedtype.ME"]' 'Self::ME'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
