# Research: sources/rust/tests/rustdoc-html/intra-doc/link-in-footnotes-132208.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/link-in-footnotes-132208.rs` is a small Rust crate or auxiliary crate named by `link-in-footnotes-132208` with 25 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: Rustdoc has multiple passes and if the footnote pass is run before the link replacer / one, intra doc links are not generated inside footnote definitions. This test / therefore ensures that intra-doc link are correctly generated inside footnote / definitions. / Regression test for <https://github.com/rust-lang/rust/issues/132208>..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Bar`, `struct Foo`.
Rustdoc-test directives: has=3.
Representative checks: `//@ has 'foo/index.html'`; `//@ has - '//*[@class="docblock"]//a[@href="struct.Bar.html"]' 'a'`; `//@ has - '//*[@class="docblock"]//*[@class="footnotes"]//a[@href="struct.Foo.html"]' 'b'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 3.
Observed generated pages include: `foo/index.html`, `struct.Bar.html`, `struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
