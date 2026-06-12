# Research: sources/rust/tests/rustdoc-html/reexport/reexport-attr-merge.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexport-attr-merge.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexport-attr-merge` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Foo

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(doc_cfg)]
- #[doc(hidden, cfg(feature = "foo"))]
- #[doc(hidden, no_inline, cfg(feature = "bar"))]
- #[doc(hidden, inline)]
- #[doc(inline)]

Representative documentation payload:
- #[doc(hidden, cfg(feature = "foo"))]
- #[doc(hidden, no_inline, cfg(feature = "bar"))]
- #[doc(hidden, inline)]
- #[doc(inline)]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ count - '//a[@class="struct"]' 1
- //@ has - '//*[@class="stab portability"]' 'foo'
- //@ !has - '//*[@class="stab portability"]' 'bar'
- //@ has - '//a[@class="struct"]' 'Bar'
- //@ !has - '//*[@id="reexport.Bar2"]' 'pub use Foo2 as Bar2;'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use Foo as Foo1
- pub use Foo1 as Foo2
- pub use Foo2 as Bar
- pub use Foo2 as Bar2

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexport-attr-merge.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexport-attr-merge.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ count - '//a[@class="struct"]' 1
- //@ has - '//*[@class="stab portability"]' 'foo'
- //@ !has - '//*[@class="stab portability"]' 'bar'
- //@ has - '//a[@class="struct"]' 'Bar'
- //@ !has - '//*[@id="reexport.Bar2"]' 'pub use Foo2 as Bar2;'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
