# Research: sources/rust/tests/rustdoc-html/jump-to-def/derive-macro.rs

## Purpose

`sources/rust/tests/rustdoc-html/jump-to-def/derive-macro.rs` is a Rust rustdoc HTML test fixture for jump-to-definition markup, centered on the `derive-macro` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Bar

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[derive(Debug, PartialEq)]

Representative documentation payload:
- [Debug][derive@Debug] and [PartialEq][derive@PartialEq]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'foo/struct.Bar.html'
- //@ has - '//a[@href="{{channel}}/core/fmt/macros/derive.Debug.html"]' 'Debug'
- //@ has - '//a[@href="{{channel}}/core/cmp/derive.PartialEq.html"]' 'PartialEq'
- //@ has - '//a[@href="{{channel}}/core/fmt/macros/derive.Debug.html"]/@title' 'derive core::fmt::macros::Debug'
- //@ has - '//a[@href="{{channel}}/core/cmp/derive.PartialEq.html"]/@title' 'derive core::cmp::PartialEq'
- //@ has 'src/foo/derive-macro.rs.html'
- //@ has - '//a[@href="{{channel}}/core/fmt/macros/derive.Debug.html"]' 'Debug'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for jump-to-definition markup, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/jump-to-def/derive-macro.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/jump-to-def/derive-macro.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is jump-to-definition markup; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a jump-to-definition markup fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'foo/struct.Bar.html'
- //@ has - '//a[@href="{{channel}}/core/fmt/macros/derive.Debug.html"]' 'Debug'
- //@ has - '//a[@href="{{channel}}/core/cmp/derive.PartialEq.html"]' 'PartialEq'
- //@ has - '//a[@href="{{channel}}/core/fmt/macros/derive.Debug.html"]/@title' 'derive core::fmt::macros::Debug'
- //@ has - '//a[@href="{{channel}}/core/cmp/derive.PartialEq.html"]/@title' 'derive core::cmp::PartialEq'
- //@ has 'src/foo/derive-macro.rs.html'
- //@ has - '//a[@href="{{channel}}/core/fmt/macros/derive.Debug.html"]' 'Debug'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
