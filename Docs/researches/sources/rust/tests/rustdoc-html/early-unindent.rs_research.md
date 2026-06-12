# Research: sources/rust/tests/rustdoc-html/early-unindent.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/early-unindent.rs` is a small Rust crate or auxiliary crate named by `early-unindent` with 27 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: This is a regression for https://github.com/rust-lang/rust/issues/96079..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function whatever`, `function by_name`, `struct S`, `enum Foo`, `module app`, `module enums`.
Implementation blocks under test: `impl S`, `impl Foo`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has 'foo/app/struct.S.html'`; `//@ has - '//a[@href="../enums/enum.Foo.html#method.by_name"]' 'Foo::by_name'`.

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

Directive mix: `has` 2.
Observed generated pages include: `foo/app/struct.S.html`, `../enums/enum.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
