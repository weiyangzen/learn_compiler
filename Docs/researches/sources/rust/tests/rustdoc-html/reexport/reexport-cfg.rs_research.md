# Research: sources/rust/tests/rustdoc-html/reexport/reexport-cfg.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/reexport-cfg.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `reexport-cfg` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod foo
- struct Bar
- struct Bar2

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(doc_cfg)]
- #[cfg(not(feature = "foo"))]
- #[doc(cfg(not(feature = "bar")))]
- #[cfg(not(feature = "lie"))]
- #[doc(cfg(not(feature = "cake")))]
- #[cfg(not(feature = "robot"))]
- #[doc(cfg(not(feature = "cat")))]

Representative documentation payload:
- #[doc(cfg(not(feature = "bar")))]
- #[doc(cfg(not(feature = "cake")))]
- #[doc(cfg(not(feature = "cat")))]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ has - '//dt' 'BabarNon-lie'
- //@ has - '//dt' 'Babar2Non-cake'
- //@ has - '//*[@class="item-table reexports"]/dt' 'pub use crate::Babar as Elephant;Non-robot'
- //@ has - '//*[@class="item-table reexports"]/dt' 'pub use crate::Babar2 as Elephant2;Non-cat'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::foo::Bar as Babar
- pub use crate::foo::Bar2 as Babar2
- pub use crate::Babar as Elephant
- pub use crate::Babar2 as Elephant2

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/reexport-cfg.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/reexport-cfg.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ has - '//dt' 'BabarNon-lie'
- //@ has - '//dt' 'Babar2Non-cake'
- //@ has - '//*[@class="item-table reexports"]/dt' 'pub use crate::Babar as Elephant;Non-robot'
- //@ has - '//*[@class="item-table reexports"]/dt' 'pub use crate::Babar2 as Elephant2;Non-cat'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
