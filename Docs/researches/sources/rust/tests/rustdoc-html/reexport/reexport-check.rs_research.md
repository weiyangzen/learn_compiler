# Research: sources/rust/tests/rustdoc-html/reexport/reexport-check.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexport-check.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexport-check` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[allow(deprecated, deprecated_in_future)]
- #[doc(inline)]

Representative documentation payload:
- #[doc(inline)]

Compiletest directives are part of the test API:
- //@ aux-build:reexport-check.rs
- //@ !has 'foo/index.html' '//code' 'pub use self::i32;'
- //@ has 'foo/i32/index.html'
- //@ !has 'foo/index.html' '//code' 'pub use self::string::String;'
- //@ has 'foo/index.html' '//dt' 'String'
- //@ count 'foo/index.html' '//span[@class="stab deprecated"]' 1
- //@ has 'foo/index.html' '//dd' 'Docs in original'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:reexport-check.rs
- extern crate reexport_check
- pub use std::i32
- pub use std::string::String
- pub use reexport_check::S

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexport-check.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexport-check.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:reexport-check.rs
- //@ !has 'foo/index.html' '//code' 'pub use self::i32;'
- //@ has 'foo/i32/index.html'
- //@ !has 'foo/index.html' '//code' 'pub use self::string::String;'
- //@ has 'foo/index.html' '//dt' 'String'
- //@ count 'foo/index.html' '//span[@class="stab deprecated"]' 1
- //@ has 'foo/index.html' '//dd' 'Docs in original'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
