# Research: sources/rust/tests/rustdoc-html/source-code-pages/check-source-code-urls-to-def.rs

## Purpose

`sources/rust/tests/rustdoc-html/source-code-pages/check-source-code-urls-to-def.rs` is a Rust rustdoc HTML test fixture for source code page rendering, centered on the `check-source-code-urls-to-def` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod bar
- struct Foo
- impl Foo
- fn hello
- fn babar
- fn foo
- fn foo2
- trait AnotherTrait

Important crate/item attributes include:
- #![feature(rustc_attrs)]
- #![crate_name = "foo"]
- #[path = "auxiliary/source-code-bar.rs"]
- #[rustc_doc_primitive = "bool"]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ aux-build:source_code.rs
- //@ build-aux-docs
- //@ has 'src/foo/check-source-code-urls-to-def.rs.html'
- //@ has - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#1-17"]' 'bar'
- //@ count - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#5-7"]' 4
- //@ has - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#13-17"]' 'self'
- //@ has - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#14-16"]' 'Trait'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for source code page rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:source_code.rs
- extern crate source_code
- use bar::Bar
- use bar::sub::{self, Trait}

## Integration Points

`sources/rust/tests/rustdoc-html/source-code-pages/check-source-code-urls-to-def.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/source-code-pages/check-source-code-urls-to-def.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is source code page rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a source code page rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ aux-build:source_code.rs
- //@ build-aux-docs
- //@ has 'src/foo/check-source-code-urls-to-def.rs.html'
- //@ has - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#1-17"]' 'bar'
- //@ count - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#5-7"]' 4
- //@ has - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#13-17"]' 'self'
- //@ has - '//pre[@class="rust"]//a[@href="auxiliary/source-code-bar.rs.html#14-16"]' 'Trait'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
