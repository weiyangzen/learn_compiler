# Research: sources/rust/tests/rustdoc-html/method-list.rs

## Purpose

`sources/rust/tests/rustdoc-html/method-list.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `method-list` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Foo
- impl Foo
- fn super_long_name
- trait Disp
- fn disp_trait_method
- impl Disp for Foo
- fn disp_trait_method

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has foo/struct.Foo.html
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'super_long_name'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'Disp'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/method-list.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/method-list.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/struct.Foo.html
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'super_long_name'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'Disp'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
