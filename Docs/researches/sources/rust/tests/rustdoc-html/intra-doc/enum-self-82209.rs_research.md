# Research: sources/rust/tests/rustdoc-html/intra-doc/enum-self-82209.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/enum-self-82209.rs` is a small Rust crate or auxiliary crate named by `enum-self-82209` with 14 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/82209 / [Self::Bar::abc].

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![deny(rustdoc::broken_intra_doc_links)]`.
Public surface under test: `enum Foo`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has foo/enum.Foo.html '//a/@href' 'enum.Foo.html#variant.Bar.field.abc'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 1.
Observed generated pages include: `foo/enum.Foo.html`, `enum.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
