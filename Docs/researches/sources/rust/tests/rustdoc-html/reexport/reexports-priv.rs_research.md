# Research: sources/rust/tests/rustdoc-html/reexport/reexports-priv.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexports-priv.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexports-priv` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod outer
- mod inner
- mod re_re_exports

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ aux-build: reexports.rs
- //@ compile-flags: --document-private-items
- //@ has 'foo/macro.addr_of.html' '//*[@class="rust item-decl"]' 'pub macro addr_of($place:expr) {'
- //@ !has 'foo/macro.addr_of_crate.html'
- //@ !has 'foo/macro.addr_of_self.html'
- //@ !has 'foo/macro.addr_of_local.html'
- //@ has 'foo/struct.Foo.html' '//*[@class="rust item-decl"]' 'pub struct Foo;'
- //@ !has 'foo/struct.FooCrate.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build: reexports.rs
- extern crate reexports
- pub use reexports::addr_of
- use reexports::addr_of_local
- pub use reexports::Foo
- use reexports::FooLocal
- pub use reexports::Bar
- use reexports::BarLocal

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexports-priv.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexports-priv.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build: reexports.rs
- //@ compile-flags: --document-private-items
- //@ has 'foo/macro.addr_of.html' '//*[@class="rust item-decl"]' 'pub macro addr_of($place:expr) {'
- //@ !has 'foo/macro.addr_of_crate.html'
- //@ !has 'foo/macro.addr_of_self.html'
- //@ !has 'foo/macro.addr_of_local.html'
- //@ has 'foo/struct.Foo.html' '//*[@class="rust item-decl"]' 'pub struct Foo;'
- //@ !has 'foo/struct.FooCrate.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
