# Research: sources/rust/tests/rustdoc-html/reexport/reexport-doc-hidden.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexport-doc-hidden.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexport-doc-hidden` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- type Type

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[doc(hidden)]
- #[doc(hidden)]
- #[macro_export]
- #[doc(hidden)]

Representative documentation payload:
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="reexport.Type2"]/code' 'pub use crate::Type as Type2;'
- //@ count - '//*[@id="reexport.Type3"]' 0
- //@ !has - '//*[@id="reexport.Macro"]/code' 'pub use crate::foo as Macro;'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::Type as Type2
- pub use crate::Type as Type3
- pub use crate::foo as Macro

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexport-doc-hidden.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexport-doc-hidden.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="reexport.Type2"]/code' 'pub use crate::Type as Type2;'
- //@ count - '//*[@id="reexport.Type3"]' 0
- //@ !has - '//*[@id="reexport.Macro"]/code' 'pub use crate::foo as Macro;'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
