# Research: sources/rust/tests/rustdoc-html/intra-doc/proc-macro.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/proc-macro.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `proc-macro` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Foo
- struct Bar
- trait DeriveTrait

Important crate/item attributes include:
- #![deny(rustdoc::broken_intra_doc_links)]

Representative documentation payload:
- Link to [DeriveA], [attr_a], [DeriveB], [attr_b], [DeriveTrait]
- Link to [deriveA](derive@DeriveA) [attr](macro@attr_a)

Compiletest directives are part of the test API:
- //@ aux-build:proc-macro-macro.rs
- //@ build-aux-docs
- //@ has proc_macro/struct.Foo.html
- //@ has - '//a/@href' 'derive.DeriveA.html'
- //@ has - '//a/@href' 'attr.attr_a.html'
- //@ has - '//a/@href' 'trait.DeriveTrait.html'
- //@ has - '//a/@href' '../proc_macro_macro/derive.DeriveB.html'
- //@ has - '//a/@href' '../proc_macro_macro/attr.attr_b.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Auxiliary crates named by `aux-build` are built first and then supplied to rustdoc for cross-crate behavior. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- //@ aux-build:proc-macro-macro.rs
- extern crate proc_macro_macro
- pub use proc_macro_macro::{DeriveA, attr_a}
- use proc_macro_macro::{DeriveB, attr_b}

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/proc-macro.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/proc-macro.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ aux-build:proc-macro-macro.rs
- //@ build-aux-docs
- //@ has proc_macro/struct.Foo.html
- //@ has - '//a/@href' 'derive.DeriveA.html'
- //@ has - '//a/@href' 'attr.attr_a.html'
- //@ has - '//a/@href' 'trait.DeriveTrait.html'
- //@ has - '//a/@href' '../proc_macro_macro/derive.DeriveB.html'
- //@ has - '//a/@href' '../proc_macro_macro/attr.attr_b.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
