# Research: sources/rust/tests/rustdoc-html/primitive/primitive-raw-pointer-link-no-inlined-15318-2.rs

## Purpose

`sources/rust/tests/rustdoc-html/primitive/primitive-raw-pointer-link-no-inlined-15318-2.rs` is a Rust rustdoc HTML test fixture for primitive documentation, centered on the `primitive-raw-pointer-link-no-inlined-15318-2` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn bar

Important crate/item attributes include:
- #![crate_name="issue_15318_2"]
- #![no_std]

Compiletest directives are part of the test API:
- //@ aux-build:issue-15318.rs
- //@ ignore-cross-compile
- //@ !has issue_15318_2/fn.bar.html \

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for primitive documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:issue-15318.rs
- extern crate issue_15318
- pub use issue_15318::ptr

## Integration Points

`sources/rust/tests/rustdoc-html/primitive/primitive-raw-pointer-link-no-inlined-15318-2.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/primitive/primitive-raw-pointer-link-no-inlined-15318-2.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is primitive documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a primitive documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:issue-15318.rs
- //@ ignore-cross-compile
- //@ !has issue_15318_2/fn.bar.html \
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
