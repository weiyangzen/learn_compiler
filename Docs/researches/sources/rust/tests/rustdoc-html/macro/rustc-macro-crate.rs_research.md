# Research: sources/rust/tests/rustdoc-html/macro/rustc-macro-crate.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/rustc-macro-crate.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `rustc-macro-crate` case.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn foo

Important crate/item attributes include:
- #![crate_type = "proc-macro"]
- #[proc_macro_derive(Foo)]

Compiletest directives are part of the test API:
- //@ force-host
- //@ no-prefer-dynamic
- //@ compile-flags: --crate-type proc-macro

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- extern crate proc_macro
- use proc_macro::TokenStream

## Integration Points

`sources/rust/tests/rustdoc-html/macro/rustc-macro-crate.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/rustc-macro-crate.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ force-host
- //@ no-prefer-dynamic
- //@ compile-flags: --crate-type proc-macro
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
