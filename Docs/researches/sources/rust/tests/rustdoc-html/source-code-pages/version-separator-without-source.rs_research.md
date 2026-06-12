# Research: sources/rust/tests/rustdoc-html/source-code-pages/version-separator-without-source.rs

## Purpose

`sources/rust/tests/rustdoc-html/source-code-pages/version-separator-without-source.rs` is a Rust rustdoc HTML test fixture for source code page rendering, centered on the `version-separator-without-source` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn foo
- struct Bar
- impl Bar
- fn bar

Important crate/item attributes include:
- #![doc(html_no_source)]
- #![feature(staged_api)]
- #![stable(feature = "bar", since = "1.0")]
- #![crate_name = "foo"]
- #[stable(feature = "bar", since = "1.0")]
- #[stable(feature = "bar", since = "1.0")]
- #[stable(feature = "foobar", since = "2.0")]

Compiletest directives are part of the test API:
- //@ has foo/fn.foo.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0'
- //@ !has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · source'
- //@ has foo/struct.Bar.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0'
- //@ !has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · source'
- //@ has - '//*[@id="method.bar"]/*[@class="since rightside"]' '2.0.0'
- //@ !has - '//*[@id="method.bar"]/*[@class="rightside"]' '2.0.0 ·'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for source code page rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/source-code-pages/version-separator-without-source.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/source-code-pages/version-separator-without-source.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is source code page rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a source code page rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/fn.foo.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0'
- //@ !has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · source'
- //@ has foo/struct.Bar.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0'
- //@ !has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · source'
- //@ has - '//*[@id="method.bar"]/*[@class="since rightside"]' '2.0.0'
- //@ !has - '//*[@id="method.bar"]/*[@class="rightside"]' '2.0.0 ·'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
