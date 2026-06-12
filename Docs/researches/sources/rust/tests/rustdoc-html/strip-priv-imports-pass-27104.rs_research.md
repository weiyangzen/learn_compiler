# Research: sources/rust/tests/rustdoc-html/strip-priv-imports-pass-27104.rs

## Purpose

`sources/rust/tests/rustdoc-html/strip-priv-imports-pass-27104.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `strip-priv-imports-pass-27104` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name="issue_27104"]

Compiletest directives are part of the test API:
- //@ compile-flags:--no-defaults --passes strip-priv-imports
- //@ aux-build:empty.rs
- //@ ignore-cross-compile
- //@ has issue_27104/index.html
- //@ !hasraw - 'extern crate std'
- //@ !hasraw - 'use std::prelude::'
- //@ hasraw - 'pub extern crate empty'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:empty.rs

## Integration Points

`sources/rust/tests/rustdoc-html/strip-priv-imports-pass-27104.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/strip-priv-imports-pass-27104.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags:--no-defaults --passes strip-priv-imports
- //@ aux-build:empty.rs
- //@ ignore-cross-compile
- //@ has issue_27104/index.html
- //@ !hasraw - 'extern crate std'
- //@ !hasraw - 'use std::prelude::'
- //@ hasraw - 'pub extern crate empty'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
