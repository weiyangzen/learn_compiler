# Research: sources/rust/tests/rustdoc-html/reexport/duplicated-glob-reexport-60522.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/duplicated-glob-reexport-60522.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `duplicated-glob-reexport-60522` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod my_crate
- mod banana
- struct Yellow
- mod peach
- struct Pink
- mod banana
- struct Brown
- mod peach

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/*[@class="section-header"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="section-header"]' 'Modules'
- //@ count - '//*[@id="main-content"]/*[@class="item-table"]//*[@class="mod"]' 2
- //@ has - '//*[@id="main-content"]//*[@class="mod"]' 'banana'
- //@ has - '//*[@id="main-content"]//*[@href="banana/index.html"]' 'banana'
- //@ has - '//*[@id="main-content"]//*[@class="mod"]' 'peach'
- //@ has - '//*[@id="main-content"]//*[@href="peach/index.html"]' 'peach'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::my_crate::*

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/duplicated-glob-reexport-60522.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/duplicated-glob-reexport-60522.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/*[@class="section-header"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="section-header"]' 'Modules'
- //@ count - '//*[@id="main-content"]/*[@class="item-table"]//*[@class="mod"]' 2
- //@ has - '//*[@id="main-content"]//*[@class="mod"]' 'banana'
- //@ has - '//*[@id="main-content"]//*[@href="banana/index.html"]' 'banana'
- //@ has - '//*[@id="main-content"]//*[@class="mod"]' 'peach'
- //@ has - '//*[@id="main-content"]//*[@href="peach/index.html"]' 'peach'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
