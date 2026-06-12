# Research: sources/rust/tests/rustdoc-html/intra-doc/primitive-non-default-impl.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/primitive-non-default-impl.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `primitive-non-default-impl` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn str_methods
- fn f32_methods
- fn f64_methods

Important crate/item attributes include:
- #![deny(rustdoc::broken_intra_doc_links)]

Representative documentation payload:
- [`str::trim`]
- [`str::to_lowercase`]
- [`str::into_boxed_bytes`]
- [`str::replace`]
- [f32::powi]
- [f32::sqrt]
- [f32::mul_add]
- [`f64::powi`]

Compiletest directives are part of the test API:
- //@ has primitive_non_default_impl/fn.str_methods.html
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.trim"]' 'str::trim'
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.to_lowercase"]' 'str::to_lowercase'
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.into_boxed_bytes"]' 'str::into_boxed_bytes'
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.replace"]' 'str::replace'
- //@ has primitive_non_default_impl/fn.f32_methods.html
- //@ has - '//*[@href="{{channel}}/std/primitive.f32.html#method.powi"]' 'f32::powi'
- //@ has - '//*[@href="{{channel}}/std/primitive.f32.html#method.sqrt"]' 'f32::sqrt'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/primitive-non-default-impl.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/primitive-non-default-impl.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has primitive_non_default_impl/fn.str_methods.html
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.trim"]' 'str::trim'
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.to_lowercase"]' 'str::to_lowercase'
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.into_boxed_bytes"]' 'str::into_boxed_bytes'
- //@ has - '//*[@href="{{channel}}/std/primitive.str.html#method.replace"]' 'str::replace'
- //@ has primitive_non_default_impl/fn.f32_methods.html
- //@ has - '//*[@href="{{channel}}/std/primitive.f32.html#method.powi"]' 'f32::powi'
- //@ has - '//*[@href="{{channel}}/std/primitive.f32.html#method.sqrt"]' 'f32::sqrt'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
