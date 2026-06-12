# Research: sources/rust/tests/rustdoc-html/footnote-in-summary.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/footnote-in-summary.rs` is a small Rust crate or auxiliary crate named by `footnote-in-summary` with 18 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that no footnote reference is generated inside / summary doc. / hello [^foot] bla / [^foot]: blabla.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct S`.
Rustdoc-test directives: !has=1, has=5.
Representative checks: `//@ has 'foo/index.html'`; `//@ has - '//dd' 'hello bla'`; `//@ !has - '//dd/sup' '1'`; `//@ has 'foo/struct.S.html'`; `//@ has - '//*[@class="docblock"]//sup' '1'`; `//@ has - '//*[@class="docblock"]' 'hello 1 bla'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 1, `has` 5.
Observed generated pages include: `foo/index.html`, `foo/struct.S.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
