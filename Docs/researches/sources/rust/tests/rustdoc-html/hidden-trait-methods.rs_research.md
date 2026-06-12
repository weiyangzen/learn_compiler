# Research: sources/rust/tests/rustdoc-html/hidden-trait-methods.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/hidden-trait-methods.rs` is a small Rust crate or auxiliary crate named by `hidden-trait-methods` with 30 source lines and 10 rustdoc test directives.

Source comments/doc comments identify the local concern as: test for trait methods with `doc(hidden)`..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`, `#[doc(hidden)]`.
Public surface under test: `struct S`, `trait Trait`.
Implementation blocks under test: `impl Trait for S`.
Rustdoc-test directives: !has=4, has=6.
Representative checks: `//@ has foo/trait.Trait.html`; `//@ !has - '//*[@id="associatedtype.Foo"]' 'type Foo'`; `//@ has - '//*[@id="associatedtype.Bar"]' 'type Bar'`; `//@ !has - '//*[@id="tymethod.f"]' 'fn f()'`; `//@ has - '//*[@id="tymethod.g"]' 'fn g()'`; `//@ has foo/struct.S.html`.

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

Directive mix: `!has` 4, `has` 6.
Observed generated pages include: `foo/trait.Trait.html`, `foo/struct.S.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
