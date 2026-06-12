# Research: sources/rust/tests/rustdoc-html/source-code-pages/src-links.rs

## Purpose

`sources/rust/tests/rustdoc-html/source-code-pages/src-links.rs` is a Rust rustdoc HTML test fixture for source code page rendering, centered on the `src-links` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod qux
- mod fizz
- mod bar
- mod baz
- fn baz
- trait Foobar
- struct Foo
- fn prawns

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[path = "src-links/mod.rs"]
- #[path = "src-links/../src-links/fizz.rs"]

Representative documentation payload:
- Dox
- Dox
- Dox
- Dox
- Dox

Compiletest directives are part of the test API:
- //@ has src/foo/src-links.rs.html
- //@ has foo/index.html '//a/@href' '../src/foo/src-links.rs.html'
- //@ has src/foo/src-links.rs.html
- //@ has foo/fizz/index.html '//a/@href' '../src/foo/src-links/fizz.rs.html'
- //@ has foo/bar/index.html '//a/@href' '../../src/foo/src-links.rs.html'
- //@ has foo/bar/baz/index.html '//a/@href' '../../../src/foo/src-links.rs.html'
- //@ has foo/bar/baz/fn.baz.html '//a/@href' '../../../src/foo/src-links.rs.html'
- //@ has foo/bar/trait.Foobar.html '//a/@href' '../../src/foo/src-links.rs.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for source code page rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/source-code-pages/src-links.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/source-code-pages/src-links.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is source code page rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a source code page rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has src/foo/src-links.rs.html
- //@ has foo/index.html '//a/@href' '../src/foo/src-links.rs.html'
- //@ has src/foo/src-links.rs.html
- //@ has foo/fizz/index.html '//a/@href' '../src/foo/src-links/fizz.rs.html'
- //@ has foo/bar/index.html '//a/@href' '../../src/foo/src-links.rs.html'
- //@ has foo/bar/baz/index.html '//a/@href' '../../../src/foo/src-links.rs.html'
- //@ has foo/bar/baz/fn.baz.html '//a/@href' '../../../src/foo/src-links.rs.html'
- //@ has foo/bar/trait.Foobar.html '//a/@href' '../../src/foo/src-links.rs.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
