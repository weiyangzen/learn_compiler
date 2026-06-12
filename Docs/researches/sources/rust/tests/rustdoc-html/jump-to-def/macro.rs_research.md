# Research: sources/rust/tests/rustdoc-html/jump-to-def/macro.rs

## Purpose

`sources/rust/tests/rustdoc-html/jump-to-def/macro.rs` is a Rust rustdoc HTML test fixture for jump-to-definition markup, centered on the `macro` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[macro_use]

Compiletest directives are part of the test API:
- //@ aux-build:symbols.rs
- //@ build-aux-docs
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'src/foo/macro.rs.html'
- //@ has - '//a[@href="../../symbols/macro.symbols.html"]' 'symbols!'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for jump-to-definition markup, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:symbols.rs
- extern crate symbols

## Integration Points

`sources/rust/tests/rustdoc-html/jump-to-def/macro.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/jump-to-def/macro.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is jump-to-definition markup; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a jump-to-definition markup fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:symbols.rs
- //@ build-aux-docs
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'src/foo/macro.rs.html'
- //@ has - '//a[@href="../../symbols/macro.symbols.html"]' 'symbols!'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
