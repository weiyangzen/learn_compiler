# Research: sources/rust/tests/rustdoc-html/reexport/ice-reexport-crate-root-28927.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/ice-reexport-crate-root-28927.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `ice-reexport-crate-root-28927` case.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name="issue_28927"]

Compiletest directives are part of the test API:
- //@ aux-build:issue-28927-2.rs
- //@ aux-build:issue-28927-1.rs
- //@ ignore-cross-compile

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:issue-28927-2.rs
- //@ aux-build:issue-28927-1.rs
- pub use inner1 as foo

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/ice-reexport-crate-root-28927.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/ice-reexport-crate-root-28927.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:issue-28927-2.rs
- //@ aux-build:issue-28927-1.rs
- //@ ignore-cross-compile
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
