# Research: sources/rust/tests/rustdoc-html/sidebar/top-toc-html.rs

## Purpose

`sources/rust/tests/rustdoc-html/sidebar/top-toc-html.rs` is a Rust rustdoc HTML test fixture for sidebar and table-of-contents rendering, centered on the `top-toc-html` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(lazy_type_alias)]
- #![allow(incomplete_features)]

Representative documentation payload:
- # Basic [link](https://example.com), *emphasis*, **_very emphasis_** and `code`
- This test case covers TOC entries with rich text inside.
- Rustdoc normally supports headers with links, but for the
- TOC, that would break the layout.
- For consistency, emphasis is also filtered out.

Compiletest directives are part of the test API:
- //@ has foo/index.html
- //@ has - '//section[@id="rustdoc-toc"]/h3' 'Sections'
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/@title' 'Basic link, emphasis, very emphasis and `code`'
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]' 'Basic link, emphasis, very emphasis and code'
- //@ count - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/em' 0
- //@ count - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/a' 0
- //@ count - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/code' 1
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/code' 'code'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for sidebar and table-of-contents rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/sidebar/top-toc-html.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/sidebar/top-toc-html.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is sidebar and table-of-contents rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a sidebar and table-of-contents rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/index.html
- //@ has - '//section[@id="rustdoc-toc"]/h3' 'Sections'
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/@title' 'Basic link, emphasis, very emphasis and `code`'
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]' 'Basic link, emphasis, very emphasis and code'
- //@ count - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/em' 0
- //@ count - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/a' 0
- //@ count - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/code' 1
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#basic-link-emphasis-very-emphasis-and-code"]/code' 'code'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
