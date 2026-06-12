# Research: sources/rust/tests/rustdoc-html/private/doc-hidden-private-67851-both.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/doc-hidden-private-67851-both.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `doc-hidden-private-67851-both` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Hidden
- struct Private

Important crate/item attributes include:
- #![crate_name="foo"]
- #[doc(hidden)]

Representative documentation payload:
- #[doc(hidden)]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --document-private-items --document-hidden-items
- //@ has foo/struct.Hidden.html
- //@ has foo/struct.Private.html

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/private/doc-hidden-private-67851-both.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/doc-hidden-private-67851-both.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --document-private-items --document-hidden-items
- //@ has foo/struct.Hidden.html
- //@ has foo/struct.Private.html
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
