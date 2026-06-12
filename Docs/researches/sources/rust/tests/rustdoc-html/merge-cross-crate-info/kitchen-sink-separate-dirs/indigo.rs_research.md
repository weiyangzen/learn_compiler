# Research: sources/rust/tests/rustdoc-html/merge-cross-crate-info/kitchen-sink-separate-dirs/indigo.rs

## Purpose

`sources/rust/tests/rustdoc-html/merge-cross-crate-info/kitchen-sink-separate-dirs/indigo.rs` is a Rust rustdoc HTML test fixture for cross-crate info merge, centered on the `indigo` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Compiletest directives are part of the test API:
- //@ aux-build:tango.rs
- //@ aux-build:romeo.rs
- //@ aux-build:quebec.rs
- //@ aux-build:sierra.rs
- //@ build-aux-docs
- //@ doc-flags:--merge=finalize
- //@ doc-flags:--include-parts-dir=info/doc.parts/tango
- //@ doc-flags:--include-parts-dir=info/doc.parts/romeo

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for cross-crate info merge, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:tango.rs
- //@ aux-build:romeo.rs
- //@ aux-build:quebec.rs
- //@ aux-build:sierra.rs

## Integration Points

`sources/rust/tests/rustdoc-html/merge-cross-crate-info/kitchen-sink-separate-dirs/indigo.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/merge-cross-crate-info/kitchen-sink-separate-dirs/indigo.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is cross-crate info merge; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a cross-crate info merge fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. The merge tests are sensitive to crate names, output directories, and whether rustdoc reads, writes, overwrites, or finalizes cross-crate caches.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:tango.rs
- //@ aux-build:romeo.rs
- //@ aux-build:quebec.rs
- //@ aux-build:sierra.rs
- //@ build-aux-docs
- //@ doc-flags:--merge=finalize
- //@ doc-flags:--include-parts-dir=info/doc.parts/tango
- //@ doc-flags:--include-parts-dir=info/doc.parts/romeo
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
