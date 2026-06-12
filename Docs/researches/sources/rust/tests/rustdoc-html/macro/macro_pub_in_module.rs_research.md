# Research: sources/rust/tests/rustdoc-html/macro/macro_pub_in_module.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/macro_pub_in_module.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `macro_pub_in_module` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod inner
- macro raw_const
- macro test
- macro Clone
- mod unrenamed
- macro unrenamed
- mod private
- macro m

Important crate/item attributes include:
- #![feature(decl_macro, no_core, rustc_attrs)]
- #![crate_name = "krate"]
- #![no_core]
- #[rustc_builtin_macro]
- #[rustc_builtin_macro]
- #[rustc_macro_transparency = "semiopaque"]

Representative documentation payload:
- See issue #74355

Compiletest directives are part of the test API:
- //@ aux-build:macro_pub_in_module.rs
- //@ edition:2018
- //@ build-aux-docs
- //@ has external_crate/some_module/macro.external_macro.html
- //@ !has external_crate/macro.external_macro.html
- //@ has krate/inner/macro.raw_const.html
- //@ !has krate/macro.raw_const.html
- //@ has krate/inner/attr.test.html

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:macro_pub_in_module.rs
- extern crate external_crate
- pub use unrenamed::unrenamed
- pub use private::m as renamed
- use private2 as renamed_mod
- pub use renamed_mod::m2
- pub use ::external_crate::some_module::external_macro

## Integration Points

`sources/rust/tests/rustdoc-html/macro/macro_pub_in_module.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/macro_pub_in_module.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:macro_pub_in_module.rs
- //@ edition:2018
- //@ build-aux-docs
- //@ has external_crate/some_module/macro.external_macro.html
- //@ !has external_crate/macro.external_macro.html
- //@ has krate/inner/macro.raw_const.html
- //@ !has krate/macro.raw_const.html
- //@ has krate/inner/attr.test.html
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
