# Research: sources/rust/tests/rustdoc-html/primitive/primitive-tuple-auto-trait.rs

## Purpose

`sources/rust/tests/rustdoc-html/primitive/primitive-tuple-auto-trait.rs` is a Rust rustdoc HTML test fixture for primitive documentation, centered on the `primitive-tuple-auto-trait` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod tuple_prim

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(rustc_attrs)]
- #[rustc_doc_primitive = "tuple"]

Representative documentation payload:
- this is a test!
- # Trait implementations
- This header is hard-coded in the HTML format linking for `#[doc(fake_variadics)]`.
- To make sure it gets linked correctly, we need to make sure the hardcoded anchor
- in the code matches what rustdoc generates for the header.

Compiletest directives are part of the test API:
- //@ compile-flags: --crate-type lib
- //@ edition: 2018
- //@ has foo/primitive.tuple.html '//h1' 'Primitive Type tuple'
- //@ has - '//section[@id="main-content"]//div[@class="docblock"]//p' 'this is a test!'
- //@ has - '//h2[@id="synthetic-implementations"]' 'Auto Trait Implementations'
- //@ has - '//div[@id="synthetic-implementations-list"]//h3' 'Send'
- //@ has - '//div[@id="synthetic-implementations-list"]//h3' 'Sync'
- //@ has - '//h2[@id="trait-implementations-1"]' 'Trait implementations'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for primitive documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/primitive/primitive-tuple-auto-trait.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/primitive/primitive-tuple-auto-trait.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is primitive documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a primitive documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --crate-type lib
- //@ edition: 2018
- //@ has foo/primitive.tuple.html '//h1' 'Primitive Type tuple'
- //@ has - '//section[@id="main-content"]//div[@class="docblock"]//p' 'this is a test!'
- //@ has - '//h2[@id="synthetic-implementations"]' 'Auto Trait Implementations'
- //@ has - '//div[@id="synthetic-implementations-list"]//h3' 'Send'
- //@ has - '//div[@id="synthetic-implementations-list"]//h3' 'Sync'
- //@ has - '//h2[@id="trait-implementations-1"]' 'Trait implementations'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
