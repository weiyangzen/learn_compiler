# Research: sources/rust/tests/rustdoc-html/source-code-pages/src-links-external.rs

## Purpose

`sources/rust/tests/rustdoc-html/source-code-pages/src-links-external.rs` is a Rust rustdoc HTML test fixture for source code page rendering, centered on the `src-links-external` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[doc(inline)]

Representative documentation payload:
- #[doc(inline)]

Compiletest directives are part of the test API:
- //@ aux-build:src-links-external.rs
- //@ build-aux-docs
- //@ ignore-cross-compile
- //@ has foo/bar/index.html '//a/@href' '../../src/src_links_external/src-links-external.rs.html#1'
- //@ has foo/bar/struct.Foo.html '//a/@href' '../../src/src_links_external/src-links-external.rs.html#1'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for source code page rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:src-links-external.rs
- extern crate src_links_external
- pub use src_links_external as bar

## Integration Points

`sources/rust/tests/rustdoc-html/source-code-pages/src-links-external.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/source-code-pages/src-links-external.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is source code page rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a source code page rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:src-links-external.rs
- //@ build-aux-docs
- //@ ignore-cross-compile
- //@ has foo/bar/index.html '//a/@href' '../../src/src_links_external/src-links-external.rs.html#1'
- //@ has foo/bar/struct.Foo.html '//a/@href' '../../src/src_links_external/src-links-external.rs.html#1'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
