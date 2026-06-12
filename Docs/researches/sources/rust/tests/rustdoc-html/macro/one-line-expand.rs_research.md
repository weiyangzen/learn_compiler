# Research: sources/rust/tests/rustdoc-html/macro/one-line-expand.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/one-line-expand.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `one-line-expand` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Repro

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[just_some_proc::repro]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-macro-expansion
- //@ aux-build:one-line-expand.rs
- //@ has 'src/foo/one-line-expand.rs.html'
- //@ has - '//*[@class="comment"]' '//'
- //@ has - '//*[@class="original"]' '#[just_some_proc::repro]'
- //@ has - '//*[@class="original"]/*[@class="attr"]' '#[just_some_proc::repro]'
- //@ has - '//code/*[@class="kw"]' 'struct '

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:one-line-expand.rs
- extern crate just_some_proc

## Integration Points

`sources/rust/tests/rustdoc-html/macro/one-line-expand.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/one-line-expand.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-macro-expansion
- //@ aux-build:one-line-expand.rs
- //@ has 'src/foo/one-line-expand.rs.html'
- //@ has - '//*[@class="comment"]' '//'
- //@ has - '//*[@class="original"]' '#[just_some_proc::repro]'
- //@ has - '//*[@class="original"]/*[@class="attr"]' '#[just_some_proc::repro]'
- //@ has - '//code/*[@class="kw"]' 'struct '
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
