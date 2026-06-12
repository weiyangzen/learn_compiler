# Research: sources/rust/tests/rustdoc-html/intra-doc/link-same-name-different-disambiguator-108459.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/link-same-name-different-disambiguator-108459.rs` is a small Rust crate or auxiliary crate named by `link-same-name-different-disambiguator-108459` with 42 source lines and 10 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/pull/108459 / Ensure this doesn't ICE due to trying to slice off non-existent backticks from "S" / See [S] and [`S`] / Ensure that link texts are replaced correctly even if there are multiple links with / the same target but different text.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`, `#![deny(rustdoc::broken_intra_doc_links)]`, `#![allow(rustdoc::redundant_explicit_links)]`.
Public surface under test: `struct S`, `struct MyStruct1`, `struct MyStruct2`, `struct MyStruct3`, `struct MyStruct4`, `struct MyStruct5`, `module char`.
Rustdoc-test directives: has=10.
Representative checks: `//@ has foobar/struct.MyStruct2.html '//*[@href="char/index.html"]' 'crate::char'`; `//@ has - '//*[@href="char/index.html"]' 'char'`; `//@ has - '//*[@href="{{channel}}/std/primitive.char.html"]' 'char'`; `//@ has foobar/struct.MyStruct3.html '//*[@href="char/index.html"]' 'crate::char'`; `//@ has - '//*[@href="char/index.html"]' 'char'`; `//@ has - '//*[@href="{{channel}}/std/primitive.char.html"]' 'char'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 10.
Observed generated pages include: `foobar/struct.MyStruct2.html`, `char/index.html`, `/std/primitive.char.html`, `foobar/struct.MyStruct3.html`, `foobar/struct.MyStruct4.html`, `foobar/struct.MyStruct5.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
