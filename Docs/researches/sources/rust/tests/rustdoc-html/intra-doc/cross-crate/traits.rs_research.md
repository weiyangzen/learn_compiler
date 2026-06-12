# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/traits.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/traits.rs` is a small Rust crate or auxiliary crate named by `traits` with 15 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `struct SomeStruct`.
Implementation blocks under test: `impl SomeTrait for SomeStruct`.
Rustdoc-test directives: aux-build:traits.rs=1, build-aux-docs=1, has=2.
Representative checks: `//@ aux-build:traits.rs`; `//@ build-aux-docs`; `//@ has 'traits/struct.SomeStruct.html' '//a[@href="../inner/trait.SomeTrait.html"]' 'SomeTrait'`; `//@ has 'traits/struct.SomeStruct.html' '//a[@href="../inner/trait.SomeTrait.html"]' 'a trait'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:traits.rs`
- `extern crate inner`
- `use inner::SomeTrait`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:traits.rs` 1, `build-aux-docs` 1, `has` 2.
Observed generated pages include: `traits/struct.SomeStruct.html`, `../inner/trait.SomeTrait.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
