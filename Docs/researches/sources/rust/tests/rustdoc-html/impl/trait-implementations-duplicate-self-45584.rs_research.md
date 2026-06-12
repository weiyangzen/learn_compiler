# Research: sources/rust/tests/rustdoc-html/impl/trait-implementations-duplicate-self-45584.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/trait-implementations-duplicate-self-45584.rs` is a small Rust crate or auxiliary crate named by `trait-implementations-duplicate-self-45584` with 18 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/45584.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Foo1`, `struct Foo2`, `trait Bar`.
Implementation blocks under test: `impl Bar<Foo1, &'static Foo1> for Foo1`, `impl Bar<&'static Foo2, Foo2> for u8`.
Rustdoc-test directives: count=2, has=4.
Representative checks: `//@ has 'foo/struct.Foo1.html'`; `//@ count - '//*[@id="trait-implementations-list"]//*[@class="impl"]' 1`; `//@ has - '//*[@class="impl"]' "impl Bar<Foo1, &'static Foo1> for Foo1"`; `//@ has 'foo/struct.Foo2.html'`; `//@ count - '//*[@id="trait-implementations-list"]//*[@class="impl"]' 1`; `//@ has - '//*[@class="impl"]' "impl Bar<&'static Foo2, Foo2> for u8"`.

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

Directive mix: `count` 2, `has` 4.
Observed generated pages include: `foo/struct.Foo1.html`, `foo/struct.Foo2.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
