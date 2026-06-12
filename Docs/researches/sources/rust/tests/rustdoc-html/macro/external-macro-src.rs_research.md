# Research: sources/rust/tests/rustdoc-html/macro/external-macro-src.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/external-macro-src.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `external-macro-src` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[macro_use]

Compiletest directives are part of the test API:
- //@ aux-build:external-macro-src.rs
- //@ has foo/index.html '//a[@href="../src/foo/external-macro-src.rs.html#3-12"]' 'Source'
- //@ has foo/struct.Foo.html
- //@ has - '//a[@href="../src/foo/external-macro-src.rs.html#12"]' 'Source'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:external-macro-src.rs
- extern crate external_macro_src

## Integration Points

`sources/rust/tests/rustdoc-html/macro/external-macro-src.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/external-macro-src.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:external-macro-src.rs
- //@ has foo/index.html '//a[@href="../src/foo/external-macro-src.rs.html#3-12"]' 'Source'
- //@ has foo/struct.Foo.html
- //@ has - '//a[@href="../src/foo/external-macro-src.rs.html#12"]' 'Source'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
