# Research: sources/rust/tests/rustdoc-html/impl/duplicated_impl.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/duplicated_impl.rs` is a small Rust crate or auxiliary crate named by `duplicated-impl` with 15 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that the same implementation doesn't show more than once. / It's a regression test for https://github.com/rust-lang/rust/issues/96036. / We check that there is only one "impl<T> Something<Whatever> for T" listed in the / blanket implementations..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Whatever`, `trait Something`.
Implementation blocks under test: `impl Something<Whatever> for T`.
Rustdoc-test directives: count=1, has=1.
Representative checks: `//@ has 'foo/struct.Whatever.html'`; `//@ count - '//*[@id="blanket-implementations-list"]/section[@class="impl"]' 1`.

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

Directive mix: `count` 1, `has` 1.
Observed generated pages include: `foo/struct.Whatever.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
