# Research: sources/rust/tests/rustdoc-html/impl/impl-everywhere.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-everywhere.rs` is a small Rust crate or auxiliary crate named by `impl-everywhere` with 31 source lines and 6 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function foo`, `function foo2`, `function foo_foo`, `function foo_foo_foo`, `struct Bar`, `trait Foo`, `trait Foo2`.
Implementation blocks under test: `impl Foo for Bar`, `impl Foo2 for Bar`.
Rustdoc-test directives: has=6.
Representative checks: `//@ has foo/fn.foo.html '//section[@id="main-content"]//pre' "x: &'x impl Foo"`; `//@ has foo/fn.foo.html '//section[@id="main-content"]//pre' "-> &'x impl Foo"`; `//@ has foo/fn.foo2.html '//section[@id="main-content"]//pre' "x: &'x impl Foo"`; `//@ has foo/fn.foo2.html '//section[@id="main-content"]//pre' '-> impl Foo2'`; `//@ has foo/fn.foo_foo.html '//section[@id="main-content"]//pre' '-> impl Foo + Foo2'`; `//@ has foo/fn.foo_foo_foo.html '//section[@id="main-content"]//pre' "x: &'x (impl Foo + Foo2)"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 6.
Observed generated pages include: `foo/fn.foo.html`, `foo/fn.foo2.html`, `foo/fn.foo_foo.html`, `foo/fn.foo_foo_foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
