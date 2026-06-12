# Research: sources/rust/tests/rustdoc-html/private/macro-document-private-duplicate.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/macro-document-private-duplicate.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `macro-document-private-duplicate` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Representative documentation payload:
- Doc 1.
- Doc 2.

Compiletest directives are part of the test API:
- //@ ignore-test (fails spuriously, see issue #89228)
- //@ compile-flags: --document-private-items
- //@ hasraw macro_document_private_duplicate/index.html 'Doc 1.'
- //@ hasraw macro_document_private_duplicate/macro.a_macro.html 'Doc 1.'
- //@ hasraw macro_document_private_duplicate/index.html 'Doc 2.'
- //@ !hasraw macro_document_private_duplicate/macro.a_macro.html 'Doc 2.'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/private/macro-document-private-duplicate.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/macro-document-private-duplicate.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ ignore-test (fails spuriously, see issue #89228)
- //@ compile-flags: --document-private-items
- //@ hasraw macro_document_private_duplicate/index.html 'Doc 1.'
- //@ hasraw macro_document_private_duplicate/macro.a_macro.html 'Doc 1.'
- //@ hasraw macro_document_private_duplicate/index.html 'Doc 2.'
- //@ !hasraw macro_document_private_duplicate/macro.a_macro.html 'Doc 2.'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
