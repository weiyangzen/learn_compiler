# Research: sources/rust/tests/rustdoc-html/source-code-pages/source-version-separator.rs

## Purpose

`sources/rust/tests/rustdoc-html/source-code-pages/source-version-separator.rs` is a Rust rustdoc HTML test fixture for source code page rendering, centered on the `source-version-separator` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- trait Bar
- fn foo
- struct Foo
- impl Foo
- fn foofoo
- impl Bar for Foo
- fn foo

Important crate/item attributes include:
- #![stable(feature = "bar", since = "1.0")]
- #![crate_name = "foo"]
- #![feature(staged_api)]
- #[stable(feature = "bar", since = "1.0")]
- #[stable(feature = "foobar", since = "3.0")]
- #[stable(feature = "baz", since = "1.0")]
- #[stable(feature = "foobar", since = "3.0")]
- #[stable(feature = "yolo", since = "4.0")]

Compiletest directives are part of the test API:
- //@ has foo/trait.Bar.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · Source'
- //@ has - '//*[@id="tymethod.foo"]/*[@class="rightside"]' '3.0.0 · Source'
- //@ has - '//div[@id="implementors-list"]//*[@class="rightside"]' '4.0.0 · Source'
- //@ has foo/struct.Foo.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · Source'
- //@ has - '//*[@id="method.foofoo"]/*[@class="rightside"]' '3.0.0 · Source'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for source code page rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/source-code-pages/source-version-separator.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/source-code-pages/source-version-separator.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is source code page rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a source code page rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/trait.Bar.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · Source'
- //@ has - '//*[@id="tymethod.foo"]/*[@class="rightside"]' '3.0.0 · Source'
- //@ has - '//div[@id="implementors-list"]//*[@class="rightside"]' '4.0.0 · Source'
- //@ has foo/struct.Foo.html
- //@ has - '//div[@class="main-heading"]/*[@class="sub-heading"]' '1.0.0 · Source'
- //@ has - '//*[@id="method.foofoo"]/*[@class="rightside"]' '3.0.0 · Source'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
