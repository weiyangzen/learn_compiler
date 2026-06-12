# Research: sources/rust/tests/rustdoc-html/intra-doc/deprecated.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/deprecated.rs` is a small Rust crate or auxiliary crate named by `deprecated` with 13 source lines and 3 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#[deprecated = "[start][std::ops::Range::start]"]`, `#[deprecated(since = "0.0.0", note = "[not_found][std::io::ErrorKind::NotFound]")]`, `#[deprecated(note = "[not_found][std::io::ErrorKind::NotFound]", since = "0.0.0")]`.
Public surface under test: `struct A`, `struct B1`, `struct B2`.
Rustdoc-test directives: has=3.
Representative checks: `//@ has deprecated/struct.A.html '//a[@href="{{channel}}/core/ops/range/struct.Range.html#structfield.start"]' 'start'`; `//@ has deprecated/struct.B1.html '//a[@href="{{channel}}/core/io/error/enum.ErrorKind.html#variant.NotFound"]' 'not_found'`; `//@ has deprecated/struct.B2.html '//a[@href="{{channel}}/core/io/error/enum.ErrorKind.html#variant.NotFound"]' 'not_found'`.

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
Observed generated pages include: `deprecated/struct.A.html`, `/core/ops/range/struct.Range.html`, `deprecated/struct.B1.html`, `/core/io/error/enum.ErrorKind.html`, `deprecated/struct.B2.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
