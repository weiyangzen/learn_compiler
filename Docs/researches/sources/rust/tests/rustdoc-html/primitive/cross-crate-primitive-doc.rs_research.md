# Research: sources/rust/tests/rustdoc-html/primitive/cross-crate-primitive-doc.rs

## Purpose

`sources/rust/tests/rustdoc-html/primitive/cross-crate-primitive-doc.rs` is a Rust rustdoc HTML test fixture for primitive documentation, centered on the `cross-crate-primitive-doc` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- trait PointeeSized
- trait MetaSized
- trait Sized
- fn foo

Important crate/item attributes include:
- #![feature(no_core, lang_items)]
- #![no_core]
- #[lang = "pointee_sized"]
- #[lang = "meta_sized"]
- #[lang = "sized"]

Representative documentation payload:
- [link](usize)

Compiletest directives are part of the test API:
- //@ aux-build:primitive-doc.rs
- //@ compile-flags: --extern-html-root-url=primitive_doc=../ -Z unstable-options
- //@ only-linux
- //@ has 'cross_crate_primitive_doc/fn.foo.html' '//a[@href="../primitive_doc/primitive.usize.html"]' 'usize'
- //@ has 'cross_crate_primitive_doc/fn.foo.html' '//a[@href="../primitive_doc/primitive.usize.html"]' 'link'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for primitive documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:primitive-doc.rs
- //@ compile-flags: --extern-html-root-url=primitive_doc=../ -Z unstable-options
- extern crate primitive_doc

## Integration Points

`sources/rust/tests/rustdoc-html/primitive/cross-crate-primitive-doc.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/primitive/cross-crate-primitive-doc.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is primitive documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a primitive documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:primitive-doc.rs
- //@ compile-flags: --extern-html-root-url=primitive_doc=../ -Z unstable-options
- //@ only-linux
- //@ has 'cross_crate_primitive_doc/fn.foo.html' '//a[@href="../primitive_doc/primitive.usize.html"]' 'usize'
- //@ has 'cross_crate_primitive_doc/fn.foo.html' '//a[@href="../primitive_doc/primitive.usize.html"]' 'link'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
