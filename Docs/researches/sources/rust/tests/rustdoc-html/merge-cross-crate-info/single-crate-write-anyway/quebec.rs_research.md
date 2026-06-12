# Research: sources/rust/tests/rustdoc-html/merge-cross-crate-info/single-crate-write-anyway/quebec.rs

## Purpose

`sources/rust/tests/rustdoc-html/merge-cross-crate-info/single-crate-write-anyway/quebec.rs` is a Rust rustdoc HTML test fixture for cross-crate info merge, centered on the `quebec` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Quebec

Compiletest directives are part of the test API:
- //@ doc-flags:--parts-out-dir=info/doc.parts/quebec
- //@ doc-flags:--enable-index-page
- //@ doc-flags:-Zunstable-options
- //@ has index.html
- //@ has index.html '//h1' 'List of all crates'
- //@ has index.html '//ul[@class="all-items"]//a[@href="quebec/index.html"]' 'quebec'
- //@ has quebec/struct.Quebec.html
- //@ hasraw search.index/name/*.js 'Quebec'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for cross-crate info merge, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/merge-cross-crate-info/single-crate-write-anyway/quebec.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/merge-cross-crate-info/single-crate-write-anyway/quebec.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is cross-crate info merge; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a cross-crate info merge fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. The merge tests are sensitive to crate names, output directories, and whether rustdoc reads, writes, overwrites, or finalizes cross-crate caches.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ doc-flags:--parts-out-dir=info/doc.parts/quebec
- //@ doc-flags:--enable-index-page
- //@ doc-flags:-Zunstable-options
- //@ has index.html
- //@ has index.html '//h1' 'List of all crates'
- //@ has index.html '//ul[@class="all-items"]//a[@href="quebec/index.html"]' 'quebec'
- //@ has quebec/struct.Quebec.html
- //@ hasraw search.index/name/*.js 'Quebec'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
