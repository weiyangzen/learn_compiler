# Research: sources/rust/tests/rustdoc-html/synthetic_auto/crate-local.rs

## Purpose

`sources/rust/tests/rustdoc-html/synthetic_auto/crate-local.rs` is a Rust rustdoc HTML test fixture for synthetic auto-trait rendering, centered on the `crate-local` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Peach

Important crate/item attributes include:
- #![feature(auto_traits)]

Compiletest directives are part of the test API:
- //@ has crate_local/struct.Peach.html
- //@ has - '//h3[@class="code-header"]' 'impl Banana for Peach'
- //@ has - '//h3[@class="code-header"]' 'impl Send for Peach'
- //@ has - '//h3[@class="code-header"]' 'impl Sync for Peach'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for synthetic auto-trait rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/synthetic_auto/crate-local.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/synthetic_auto/crate-local.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is synthetic auto-trait rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a synthetic auto-trait rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has crate_local/struct.Peach.html
- //@ has - '//h3[@class="code-header"]' 'impl Banana for Peach'
- //@ has - '//h3[@class="code-header"]' 'impl Send for Peach'
- //@ has - '//h3[@class="code-header"]' 'impl Sync for Peach'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
