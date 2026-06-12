# Research: sources/rust/tests/rustdoc-html/remove-duplicates.rs

## Purpose

`sources/rust/tests/rustdoc-html/remove-duplicates.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `remove-duplicates` case.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod foo
- mod bar
- trait Foo
- fn foo

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ count foo/index.html '//*[@class="trait"]' 1

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use bar::*
- pub use foo::bar::*
- pub use foo::*

## Integration Points

`sources/rust/tests/rustdoc-html/remove-duplicates.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/remove-duplicates.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ count foo/index.html '//*[@class="trait"]' 1
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
