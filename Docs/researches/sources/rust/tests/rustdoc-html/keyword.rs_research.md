# Research: sources/rust/tests/rustdoc-html/keyword.rs

## Purpose

`sources/rust/tests/rustdoc-html/keyword.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `keyword` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod foo
- mod bar

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(rustdoc_internals)]
- #[doc(keyword = "match")]
- #[doc(keyword = "break")]

Representative documentation payload:
- #[doc(keyword = "match")]
- this is a test!
- #[doc(keyword = "break")]
- hello

Compiletest directives are part of the test API:
- //@ has foo/index.html '//h2[@id="keywords"]' 'Keywords'
- //@ has foo/index.html '//a[@href="keyword.match.html"]' 'match'
- //@ has foo/index.html '//div[@class="sidebar-elems"]//li/a' 'Keywords'
- //@ has foo/index.html '//div[@class="sidebar-elems"]//li/a/@href' '#keywords'
- //@ has foo/keyword.match.html '//h1' 'Keyword match'
- //@ has foo/keyword.match.html '//section[@id="main-content"]//div[@class="docblock"]//p' 'this is a test!'
- //@ has foo/index.html '//a/@href' '../foo/index.html'
- //@ !has foo/foo/index.html

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/keyword.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/keyword.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/index.html '//h2[@id="keywords"]' 'Keywords'
- //@ has foo/index.html '//a[@href="keyword.match.html"]' 'match'
- //@ has foo/index.html '//div[@class="sidebar-elems"]//li/a' 'Keywords'
- //@ has foo/index.html '//div[@class="sidebar-elems"]//li/a/@href' '#keywords'
- //@ has foo/keyword.match.html '//h1' 'Keyword match'
- //@ has foo/keyword.match.html '//section[@id="main-content"]//div[@class="docblock"]//p' 'this is a test!'
- //@ has foo/index.html '//a/@href' '../foo/index.html'
- //@ !has foo/foo/index.html
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
