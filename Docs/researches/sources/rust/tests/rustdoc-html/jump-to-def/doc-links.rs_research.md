# Research: sources/rust/tests/rustdoc-html/jump-to-def/doc-links.rs

## Purpose

`sources/rust/tests/rustdoc-html/jump-to-def/doc-links.rs` is a Rust rustdoc HTML test fixture for jump-to-definition markup, centered on the `doc-links` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Bar
- enum Enum
- struct Struct
- impl Struct
- fn foo
- fn foo2
- fn bar
- fn bar

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'src/foo/doc-links.rs.html'
- //@ has - '//a[@href="../../foo/struct.Bar.html"]' 'Bar'
- //@ has - '//a[@href="../../foo/struct.Foo.html"]' 'Foo'
- //@ has - '//a[@href="../../foo/enum.Enum.html"]' 'Enum'
- //@ has - '//a[@href="../../foo/struct.Struct.html"]' 'Struct'
- //@ has - '//a[@href="../../foo/trait.Trait.html"]' 'Trait'
- //@ has - '//a[@href="../../foo/union.Union.html"]' 'Union'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for jump-to-definition markup, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/jump-to-def/doc-links.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/jump-to-def/doc-links.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is jump-to-definition markup; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a jump-to-definition markup fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'src/foo/doc-links.rs.html'
- //@ has - '//a[@href="../../foo/struct.Bar.html"]' 'Bar'
- //@ has - '//a[@href="../../foo/struct.Foo.html"]' 'Foo'
- //@ has - '//a[@href="../../foo/enum.Enum.html"]' 'Enum'
- //@ has - '//a[@href="../../foo/struct.Struct.html"]' 'Struct'
- //@ has - '//a[@href="../../foo/trait.Trait.html"]' 'Trait'
- //@ has - '//a[@href="../../foo/union.Union.html"]' 'Union'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
