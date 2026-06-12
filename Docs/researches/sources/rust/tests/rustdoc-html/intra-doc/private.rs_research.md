# Research: sources/rust/tests/rustdoc-html/intra-doc/private.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/private.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `private` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct DocMe
- struct DontDocMe
- impl DontDocMe
- fn f

Important crate/item attributes include:
- #![allow(rustdoc::private_intra_doc_links)]
- #![crate_name = "private"]

Representative documentation payload:
- docs [DontDocMe] [DontDocMe::f] [DontDocMe::x]

Compiletest directives are part of the test API:
- //@ compile-flags: --document-private-items
- //@ has private/struct.DocMe.html '//*a[@href="struct.DontDocMe.html"]' 'DontDocMe'
- //@ has private/struct.DocMe.html '//*a[@href="struct.DontDocMe.html#method.f"]' 'DontDocMe::f'
- //@ has private/struct.DocMe.html '//*a[@href="struct.DontDocMe.html#structfield.x"]' 'DontDocMe::x'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/private.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/private.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: --document-private-items
- //@ has private/struct.DocMe.html '//*a[@href="struct.DontDocMe.html"]' 'DontDocMe'
- //@ has private/struct.DocMe.html '//*a[@href="struct.DontDocMe.html#method.f"]' 'DontDocMe::f'
- //@ has private/struct.DocMe.html '//*a[@href="struct.DontDocMe.html#structfield.x"]' 'DontDocMe::x'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
