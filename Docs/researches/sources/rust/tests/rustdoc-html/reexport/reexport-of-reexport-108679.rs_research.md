# Research: sources/rust/tests/rustdoc-html/reexport/reexport-of-reexport-108679.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexport-of-reexport-108679.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexport-of-reexport-108679` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod a
- mod b
- struct B
- struct A

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has 'foo/a/index.html'
- //@ count - '//*[@id="main-content"]//*[@class="item-table"]' 1
- //@ has - '//*[@id="structs"]' 'Structs'
- //@ has - '//*[@id="main-content"]//a[@href="struct.A.html"]' 'A'
- //@ has - '//*[@id="main-content"]//a[@href="struct.B.html"]' 'B'
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="structs"]' 'Structs'
- //@ has - '//*[@id="reexports"]' 'Re-exports'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use self::b::B
- pub use self::a::{A, B}

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexport-of-reexport-108679.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexport-of-reexport-108679.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/a/index.html'
- //@ count - '//*[@id="main-content"]//*[@class="item-table"]' 1
- //@ has - '//*[@id="structs"]' 'Structs'
- //@ has - '//*[@id="main-content"]//a[@href="struct.A.html"]' 'A'
- //@ has - '//*[@id="main-content"]//a[@href="struct.B.html"]' 'B'
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="structs"]' 'Structs'
- //@ has - '//*[@id="reexports"]' 'Re-exports'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
