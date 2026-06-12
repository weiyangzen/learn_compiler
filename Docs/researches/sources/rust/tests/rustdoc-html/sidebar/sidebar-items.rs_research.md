# Research: sources/rust/tests/rustdoc-html/sidebar/sidebar-items.rs

## Purpose

`sources/rust/tests/rustdoc-html/sidebar/sidebar-items.rs` is a Rust rustdoc HTML test fixture for sidebar and table-of-contents rendering, centered on the `sidebar-items` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- trait Foo
- const FOO
- const BAR
- type Extra
- type Output
- fn foo
- fn bar
- trait DynCompatible

Important crate/item attributes include:
- #![feature(associated_type_defaults)]
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has foo/trait.Foo.html
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#required-methods"]' 'Required Methods'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'bar'
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#provided-methods"]' 'Provided Methods'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'foo'
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#required-associated-consts"]' 'Required Associated Constants'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'FOO'
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#provided-associated-consts"]' 'Provided Associated Constants'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for sidebar and table-of-contents rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/sidebar/sidebar-items.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/sidebar/sidebar-items.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is sidebar and table-of-contents rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a sidebar and table-of-contents rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/trait.Foo.html
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#required-methods"]' 'Required Methods'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'bar'
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#provided-methods"]' 'Provided Methods'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'foo'
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#required-associated-consts"]' 'Required Associated Constants'
- //@ has - '//*[@class="sidebar-elems"]//section//a' 'FOO'
- //@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#provided-associated-consts"]' 'Provided Associated Constants'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
