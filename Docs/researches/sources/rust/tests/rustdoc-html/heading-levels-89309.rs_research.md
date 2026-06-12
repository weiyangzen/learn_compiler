# Research: sources/rust/tests/rustdoc-html/heading-levels-89309.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/heading-levels-89309.rs` is a small Rust crate or auxiliary crate named by `heading-levels-89309` with 31 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/89309 / # Trait examples / # Function examples / # Implementation header / # Trait implementation header.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function bar`, `struct Foo`, `trait Read`.
Implementation blocks under test: `impl Foo`, `impl Read for Foo`.
Rustdoc-test directives: has=6.
Representative checks: `//@ has foo/trait.Read.html`; `//@ has - '//h2' 'Trait examples'`; `//@ has - '//h5' 'Function examples'`; `//@ has foo/struct.Foo.html`; `//@ has - '//h5' 'Implementation header'`; `//@ has - '//h5' 'Trait implementation header'`.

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

Directive mix: `has` 6.
Observed generated pages include: `foo/trait.Read.html`, `foo/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
