# Research: sources/rust/tests/rustdoc-html/reexport/reexport-of-doc-hidden.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexport-of-doc-hidden.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexport-of-doc-hidden` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Bar
- fn fofo
- mod sub

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[doc(hidden)]
- #[macro_export]
- #[doc(hidden)]

Representative documentation payload:
- #[doc(hidden)]
- #[doc(hidden)]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="reexport.Macro"]/code' 'pub use crate::foo as Macro;'
- //@ !has - '//*[@id="reexport.Macro2"]/code' 'pub use crate::foo as Macro2;'
- //@ !has - '//*[@id="reexport.Boo"]/code' 'pub use crate::Bar as Boo;'
- //@ !has - '//*[@id="reexport.Boo2"]/code' 'pub use crate::Bar as Boo2;'
- //@ has - '//*[@id="reexport.f1"]/code' 'pub use crate::fofo as f1;'
- //@ has - '//*[@id="reexport.f2"]/code' 'pub use crate::fofo as f2;'
- //@ has 'foo/sub/index.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::foo as Macro
- pub use crate::foo as Macro2
- pub use crate::Bar as Boo
- pub use crate::Bar as Boo2
- pub use crate::fofo as f1
- pub use crate::fofo as f2
- pub use crate::foo as Macro
- pub use crate::foo as Macro2

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexport-of-doc-hidden.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexport-of-doc-hidden.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ !has - '//*[@id="reexport.Macro"]/code' 'pub use crate::foo as Macro;'
- //@ !has - '//*[@id="reexport.Macro2"]/code' 'pub use crate::foo as Macro2;'
- //@ !has - '//*[@id="reexport.Boo"]/code' 'pub use crate::Bar as Boo;'
- //@ !has - '//*[@id="reexport.Boo2"]/code' 'pub use crate::Bar as Boo2;'
- //@ has - '//*[@id="reexport.f1"]/code' 'pub use crate::fofo as f1;'
- //@ has - '//*[@id="reexport.f2"]/code' 'pub use crate::fofo as f2;'
- //@ has 'foo/sub/index.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
