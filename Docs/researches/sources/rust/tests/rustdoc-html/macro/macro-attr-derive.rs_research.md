# Research: sources/rust/tests/rustdoc-html/macro/macro-attr-derive.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/macro-attr-derive.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `macro-attr-derive` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![feature(macro_attr)]
- #![feature(macro_derive)]
- #![crate_name = "foo"]
- #[macro_export]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/h2[@class="section-header"]' 3
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Attribute Macros'
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Derive Macros'
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Macros'
- //@ has - '//a[@href="macro.all.html"]' 'all'
- //@ has 'foo/macro.all.html'
- //@ has - '//*[@class="macro-info"]' 'ⓘ This is an attribute/derive/function macro'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/macro/macro-attr-derive.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/macro-attr-derive.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/h2[@class="section-header"]' 3
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Attribute Macros'
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Derive Macros'
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Macros'
- //@ has - '//a[@href="macro.all.html"]' 'all'
- //@ has 'foo/macro.all.html'
- //@ has - '//*[@class="macro-info"]' 'ⓘ This is an attribute/derive/function macro'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
