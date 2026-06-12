# Research: sources/rust/tests/rustdoc-html/private/private-use-decl-macro-47038.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/private-use-decl-macro-47038.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `private-use-decl-macro-47038` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![feature(decl_macro)]
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="macros"]' 'Macros'
- //@ !has - '//a/@href' 'macro.vec.html'
- //@ !has 'foo/macro.vec.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- use std::vec

## Integration Points

`sources/rust/tests/rustdoc-html/private/private-use-decl-macro-47038.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/private-use-decl-macro-47038.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="macros"]' 'Macros'
- //@ !has - '//a/@href' 'macro.vec.html'
- //@ !has 'foo/macro.vec.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
