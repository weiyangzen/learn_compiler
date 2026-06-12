# Research: sources/rust/tests/rustdoc-html/reexport/doc-hidden-reexports-109449.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/doc-hidden-reexports-109449.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `doc-hidden-reexports-109449` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod private_module
- struct Public
- type Bar
- mod module
- struct Public2
- type Bar2
- type Bar3
- struct FooFoo

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(no_inline)]
- #[doc(no_inline)]

Representative documentation payload:
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(no_inline)]
- #[doc(no_inline)]
- #[doc(no_inline)]

Compiletest directives are part of the test API:
- //@ has 'foo/single_reexport/index.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-table reexports"]//code' 0
- //@ !has - '//*[@href="struct.Foo.html"]' 'Foo'
- //@ !has - '//*[@id="reexport.Foo"]/code' 'pub use crate::private_module::Public as Foo;'
- //@ !has - '//*[@href="type.Foo2.html"]' 'Foo2'
- //@ !has - '//*[@id="reexport.Foo2"]/code' 'pub use crate::private_module::Bar as Foo2;'
- //@ !has - '//*[@href="type.Yo.html"]' 'Yo'
- //@ !has - '//*[@id="reexport.Yo"]/code' 'pub use crate::Bar3 as Yo;'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::private_module::Public as Foo
- pub use crate::private_module::Bar as Foo2
- pub use crate::Bar3 as Yo
- pub use crate::FooFoo as Yo2
- pub use crate::module::Public2 as Foo3
- pub use crate::module::Bar2 as Foo4
- pub use crate::private_module::Public as XFoo
- pub use crate::private_module::Bar as Foo2

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/doc-hidden-reexports-109449.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/doc-hidden-reexports-109449.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/single_reexport/index.html'
- //@ count - '//*[@id="main-content"]/*[@class="item-table reexports"]//code' 0
- //@ !has - '//*[@href="struct.Foo.html"]' 'Foo'
- //@ !has - '//*[@id="reexport.Foo"]/code' 'pub use crate::private_module::Public as Foo;'
- //@ !has - '//*[@href="type.Foo2.html"]' 'Foo2'
- //@ !has - '//*[@id="reexport.Foo2"]/code' 'pub use crate::private_module::Bar as Foo2;'
- //@ !has - '//*[@href="type.Yo.html"]' 'Yo'
- //@ !has - '//*[@id="reexport.Yo"]/code' 'pub use crate::Bar3 as Yo;'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
