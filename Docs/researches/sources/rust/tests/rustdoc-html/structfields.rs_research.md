# Research: sources/rust/tests/rustdoc-html/structfields.rs

## Purpose

`sources/rust/tests/rustdoc-html/structfields.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `structfields` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Foo
- struct Bar
- enum Qux
- struct Baz
- struct Quux

Important crate/item attributes include:
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]

Representative documentation payload:
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]

Compiletest directives are part of the test API:
- //@ has structfields/struct.Foo.html
- //@ has - //pre "pub a: ()"
- //@ has - //pre "/* private fields */"
- //@ !has - //pre "b: ()"
- //@ !has - //pre "c: usize"
- //@ has - //pre "pub d: usize"
- //@ has structfields/struct.Bar.html
- //@ has - //pre "pub a: ()"

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/structfields.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/structfields.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has structfields/struct.Foo.html
- //@ has - //pre "pub a: ()"
- //@ has - //pre "/* private fields */"
- //@ !has - //pre "b: ()"
- //@ !has - //pre "c: usize"
- //@ has - //pre "pub d: usize"
- //@ has structfields/struct.Bar.html
- //@ has - //pre "pub a: ()"
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
