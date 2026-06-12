# Research: sources/rust/tests/rustdoc-html/macro-reexport-inline.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro-reexport-inline.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `macro-reexport-inline` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod macros
- struct HiddenStruct
- struct IndirectlyHiddenStruct
- mod bar
- mod hidden_explicit
- mod hidden_wild
- mod actually_hidden
- mod actually_hidden_indirect_inner

Important crate/item attributes include:
- #![crate_name = "foo"]
- #[macro_use]
- #[macro_export]
- #[doc(hidden)]
- #[macro_export]
- #[doc(hidden)]
- #[macro_export]
- #[doc(hidden)]

Representative documentation payload:
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(hidden)]
- #[doc(inline)]

Compiletest directives are part of the test API:
- //@ has 'foo/bar/macro.explicit_macro.html'
- //@ has 'foo/bar/index.html' '//a[@href="macro.explicit_macro.html"]' 'explicit_macro'
- //@ has 'foo/bar/macro.wild_macro.html'
- //@ has 'foo/bar/index.html' '//a[@href="macro.wild_macro.html"]' 'wild_macro'
- //@ !has 'foo/bar/macro.actually_hidden_macro.html'
- //@ !has 'foo/bar/macro.actually_hidden_wild_macro.html'
- //@ !has 'foo/bar/struct.HiddenStruct.html'
- //@ !has 'foo/bar/macro.actually_hidden_indirect_macro.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::explicit_macro
- pub use crate::wild_macro
- pub use crate::actually_hidden_macro
- pub use crate::actually_hidden_indirect_macro
- pub use super::actually_hidden_indirect_inner::actually_hidden_indirect_macro
- pub use crate::IndirectlyHiddenStruct
- pub use super::actually_hidden_indirect_struct_inner::IndirectlyHiddenStruct
- pub use crate::actually_hidden_wild_macro

## Integration Points

`sources/rust/tests/rustdoc-html/macro-reexport-inline.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro-reexport-inline.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/bar/macro.explicit_macro.html'
- //@ has 'foo/bar/index.html' '//a[@href="macro.explicit_macro.html"]' 'explicit_macro'
- //@ has 'foo/bar/macro.wild_macro.html'
- //@ has 'foo/bar/index.html' '//a[@href="macro.wild_macro.html"]' 'wild_macro'
- //@ !has 'foo/bar/macro.actually_hidden_macro.html'
- //@ !has 'foo/bar/macro.actually_hidden_wild_macro.html'
- //@ !has 'foo/bar/struct.HiddenStruct.html'
- //@ !has 'foo/bar/macro.actually_hidden_indirect_macro.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
