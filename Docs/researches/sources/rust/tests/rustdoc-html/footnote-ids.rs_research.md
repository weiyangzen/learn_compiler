# Research: sources/rust/tests/rustdoc-html/footnote-ids.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/footnote-ids.rs` is a small Rust crate or auxiliary crate named by `footnote-ids` with 42 source lines and 11 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that footnotes ID are not duplicated across an item page. / This is a regression test for <https://github.com/rust-lang/rust/issues/131901>. / Link 1 [^1] / Link 1.1 [^2] / [^1]: Hiya.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function l1`, `function l2`, `function l3`, `struct Foo`.
Implementation blocks under test: `impl Foo`, `impl Foo`.
Rustdoc-test directives: has=11.
Representative checks: `//@ has 'foo/struct.Foo.html'`; `//@ has - '//a[@href="#fn1"]' '1'`; `//@ has - '//li[@id="fn1"]' 'Hiya'`; `//@ has - '//a[@href="#fn2"]' '2'`; `//@ has - '//li[@id="fn2"]' 'Tiya'`; `//@ has - '//a[@href="#fn3"]' '1'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 11.
Observed generated pages include: `foo/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
