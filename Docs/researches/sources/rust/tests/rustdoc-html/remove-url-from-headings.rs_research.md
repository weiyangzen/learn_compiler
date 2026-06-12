# Research: sources/rust/tests/rustdoc-html/remove-url-from-headings.rs

## Purpose

`sources/rust/tests/rustdoc-html/remove-url-from-headings.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `remove-url-from-headings` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn foo

Important crate/item attributes include:
- #![crate_name = "foo"]

Representative documentation payload:
- fooo
- # Implementing [stuff](http://a.a "title") somewhere
- hello
- # Another [one][two] urg
- [two]: http://b.b

Compiletest directives are part of the test API:
- //@ has foo/fn.foo.html
- //@ has - '//a[@href="http://a.a"]' 'stuff'
- //@ has - '//*[@id="implementing-stuff-somewhere"]' 'Implementing stuff somewhere'
- //@ has - '//a[@href="http://b.b"]' 'one'
- //@ has - '//*[@id="another-one-urg"]' 'Another one urg'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/remove-url-from-headings.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/remove-url-from-headings.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/fn.foo.html
- //@ has - '//a[@href="http://a.a"]' 'stuff'
- //@ has - '//*[@id="implementing-stuff-somewhere"]' 'Implementing stuff somewhere'
- //@ has - '//a[@href="http://b.b"]' 'one'
- //@ has - '//*[@id="another-one-urg"]' 'Another one urg'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
