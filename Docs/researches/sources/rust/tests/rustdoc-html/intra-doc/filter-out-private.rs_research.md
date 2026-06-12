# Research: sources/rust/tests/rustdoc-html/intra-doc/filter-out-private.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/filter-out-private.rs` is a small Rust crate or auxiliary crate named by `filter-out-private` with 27 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that private/hidden items don't create ambiguity. / This is a regression test for <https://github.com/rust-lang/rust/issues/130233>. / Do stuff with [`Thing`]. / Do stuff with [`Bar`]..

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`, `#![crate_name = "foo"]`, `#[doc(hidden)]`, `#[allow(non_snake_case)]`, `#[allow(non_snake_case)]`.
Public surface under test: `function Thing`, `function repro`, `function repro2`, `struct Thing`, `struct Bar`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has 'foo/fn.repro.html'`; `//@ has - '//*[@class="toggle top-doc"]/*[@class="docblock"]//a/@href' 'struct.Thing.html'`; `//@ has 'foo/fn.repro2.html'`; `//@ has - '//*[@class="toggle top-doc"]/*[@class="docblock"]//a/@href' 'struct.Bar.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `foo/fn.repro.html`, `struct.Thing.html`, `foo/fn.repro2.html`, `struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
