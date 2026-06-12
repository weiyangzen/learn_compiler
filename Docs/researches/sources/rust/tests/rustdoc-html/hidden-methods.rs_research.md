# Research: sources/rust/tests/rustdoc-html/hidden-methods.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/hidden-methods.rs` is a small Rust crate or auxiliary crate named by `hidden-methods` with 30 source lines and 8 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`, `#[doc(hidden)]`.
Public surface under test: `function this_should_be_hidden`, `struct Foo`, `struct Bar`, `module hidden`, `re-export hidden::Foo`, `re-export hidden::Bar`.
Implementation blocks under test: `impl Foo`, `impl Bar`.
Rustdoc-test directives: !has=2, !hasraw=4, has=2.
Representative checks: `//@ has foo/struct.Foo.html`; `//@ !hasraw - 'Methods'`; `//@ !has - '//code' 'impl Foo'`; `//@ !hasraw - 'this_should_be_hidden'`; `//@ has foo/struct.Bar.html`; `//@ !hasraw - 'Methods'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 2, `!hasraw` 4, `has` 2.
Observed generated pages include: `foo/struct.Foo.html`, `foo/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
