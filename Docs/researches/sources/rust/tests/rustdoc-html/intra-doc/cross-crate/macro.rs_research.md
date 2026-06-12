# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/macro.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/macro.rs` is a small Rust crate or auxiliary crate named by `macro` with 12 source lines and 5 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `re-export macro_inner::my_macro`, `re-export proc_macro_inner::DeriveA`.
Rustdoc-test directives: aux-build:macro_inner.rs=1, aux-build:proc_macro.rs=1, build-aux-docs=1, has=2.
Representative checks: `//@ aux-build:macro_inner.rs`; `//@ aux-build:proc_macro.rs`; `//@ build-aux-docs`; `//@ has 'macro/macro.my_macro.html' '//a[@href="../macro_inner/struct.Foo.html"]' 'Foo'`; `//@ has 'macro/derive.DeriveA.html' '//a[@href="../proc_macro_inner/derive.OtherDerive.html"]' 'OtherDerive'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:macro_inner.rs`
- `//@ aux-build:proc_macro.rs`
- `extern crate macro_inner`
- `extern crate proc_macro_inner`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:macro_inner.rs` 1, `aux-build:proc_macro.rs` 1, `build-aux-docs` 1, `has` 2.
Observed generated pages include: `macro/macro.my_macro.html`, `../macro_inner/struct.Foo.html`, `macro/derive.DeriveA.html`, `../proc_macro_inner/derive.OtherDerive.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
