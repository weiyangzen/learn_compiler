# Research: sources/rust/tests/rustdoc-html/macro/multiple-macro-rules-w-same-name-submodule-99221.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/multiple-macro-rules-w-same-name-submodule-99221.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `multiple-macro-rules-w-same-name-submodule-99221` case.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod inner

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[macro_use]
- #[macro_export]

Compiletest directives are part of the test API:
- //@ aux-build:issue-99221-aux.rs
- //@ build-aux-docs
- //@ ignore-cross-compile
- //@ count foo/index.html '//a[@class="macro"]' 1

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:issue-99221-aux.rs
- extern crate issue_99221_aux
- pub use issue_99221_aux::*

## Integration Points

`sources/rust/tests/rustdoc-html/macro/multiple-macro-rules-w-same-name-submodule-99221.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/multiple-macro-rules-w-same-name-submodule-99221.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:issue-99221-aux.rs
- //@ build-aux-docs
- //@ ignore-cross-compile
- //@ count foo/index.html '//a[@class="macro"]' 1
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
