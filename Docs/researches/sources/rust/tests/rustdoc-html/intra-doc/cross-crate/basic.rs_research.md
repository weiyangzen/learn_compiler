# Research: sources/rust/tests/rustdoc-html/intra-doc/cross-crate/basic.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/cross-crate/basic.rs` is a small Rust crate or auxiliary crate named by `basic` with 10 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: from https://github.com/rust-lang/rust/issues/65983.

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `re-export a::Bar`.
Rustdoc-test directives: aux-build:intra-doc-basic.rs=1, build-aux-docs=1, has=1.
Representative checks: `//@ aux-build:intra-doc-basic.rs`; `//@ build-aux-docs`; `//@ has 'basic/struct.Bar.html' '//a[@href="../a/struct.Foo.html"]' 'Foo'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:intra-doc-basic.rs`
- `extern crate a`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:intra-doc-basic.rs` 1, `build-aux-docs` 1, `has` 1.
Observed generated pages include: `basic/struct.Bar.html`, `../a/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
