# Research: sources/rust/tests/rustdoc-html/private/inline-private-with-intermediate-doc-hidden.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/inline-private-with-intermediate-doc-hidden.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `inline-private-with-intermediate-doc-hidden` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod private
- struct Bar3

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[doc(hidden)]

Representative documentation payload:
- Original.
- Hidden.
- #[doc(hidden)]
- Visible.

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/*[@class="section-header"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="section-header"]' 'Structs'
- //@ has - '//*[@id="main-content"]//a[@href="struct.Reexport.html"]' 'Reexport'
- //@ has - '//*[@id="main-content"]//dd' 'Visible. Original.'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::private::Bar3
- pub use self::Bar3 as Reexport

## Integration Points

`sources/rust/tests/rustdoc-html/private/inline-private-with-intermediate-doc-hidden.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/inline-private-with-intermediate-doc-hidden.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/*[@class="section-header"]' 1
- //@ has - '//*[@id="main-content"]/*[@class="section-header"]' 'Structs'
- //@ has - '//*[@id="main-content"]//a[@href="struct.Reexport.html"]' 'Reexport'
- //@ has - '//*[@id="main-content"]//dd' 'Visible. Original.'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
