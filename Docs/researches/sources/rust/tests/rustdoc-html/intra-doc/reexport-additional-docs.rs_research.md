# Research: sources/rust/tests/rustdoc-html/intra-doc/reexport-additional-docs.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/reexport-additional-docs.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `reexport-additional-docs` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn with_code
- fn me_too
- fn me_three

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[doc = "[me_too]"]
- #[doc = "has an attr in the way"]

Representative documentation payload:
- [crate::with_code]
- [different text][with_code]
- #[doc = "[me_too]"]
- This [reference link]
- #[doc = "has an attr in the way"]
- [reference link]: me_three

Compiletest directives are part of the test API:
- //@ aux-build:intra-link-reexport-additional-docs.rs
- //@ build-aux-docs
- //@ has foo/struct.Inner.html '//a[@href="fn.with_code.html"]' 'crate::with_code'
- //@ has - '//a[@href="fn.with_code.html"]' 'different text'
- //@ has - '//a[@href="fn.me_too.html"]' 'me_too'
- //@ has - '//a[@href="fn.me_three.html"]' 'reference link'
- //@ has - '//a[@href="../inner/fn.f.html"]' 'f()'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:intra-link-reexport-additional-docs.rs
- extern crate inner
- pub use inner::Inner

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/reexport-additional-docs.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/reexport-additional-docs.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:intra-link-reexport-additional-docs.rs
- //@ build-aux-docs
- //@ has foo/struct.Inner.html '//a[@href="fn.with_code.html"]' 'crate::with_code'
- //@ has - '//a[@href="fn.with_code.html"]' 'different text'
- //@ has - '//a[@href="fn.me_too.html"]' 'me_too'
- //@ has - '//a[@href="fn.me_three.html"]' 'reference link'
- //@ has - '//a[@href="../inner/fn.f.html"]' 'f()'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
