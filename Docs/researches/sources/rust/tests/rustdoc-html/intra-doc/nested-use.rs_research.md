# Research: sources/rust/tests/rustdoc-html/intra-doc/nested-use.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/nested-use.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `nested-use` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod m
- struct Foo
- struct Bar

Important crate/item attributes include:
- #![crate_name = "foo"]

Representative documentation payload:
- [`Foo`]
- [`Bar`]

Compiletest directives are part of the test API:
- //@ has foo/struct.Foo.html
- //@ has - '//a[@href="struct.Foo.html"]' 'Foo'
- //@ has - '//a[@href="struct.Bar.html"]' 'Bar'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use m::{Foo, Bar}

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/nested-use.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/nested-use.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/struct.Foo.html
- //@ has - '//a[@href="struct.Foo.html"]' 'Foo'
- //@ has - '//a[@href="struct.Bar.html"]' 'Bar'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
