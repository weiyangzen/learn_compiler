# Research: sources/rust/tests/rustdoc-html/impl/same-crate-hidden-impl-parameter.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/same-crate-hidden-impl-parameter.rs` is a small Rust crate or auxiliary crate named by `same-crate-hidden-impl-parameter` with 37 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: test for `doc(hidden)` with impl parameters in the same crate..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`, `#[doc(hidden)]`.
Public surface under test: `struct T`, `enum HiddenType`, `enum MyLibType`, `trait HiddenTrait`.
Implementation blocks under test: `impl From<HiddenType> for MyLibType`, `impl From<T<T<T<T<HiddenType>>>>> for MyLibType`, `impl HiddenTrait for MyLibType`, `impl From<MyLibType> for T<T<T<T<HiddenType>>>>`.
Rustdoc-test directives: !has=4.
Representative checks: `//@ !has foo/enum.MyLibType.html '//*[@id="impl-From%3CHiddenType%3E"]' 'impl From<HiddenType> for MyLibType'`; `//@ !has foo/enum.MyLibType.html '//*[@id="impl-From%3CT%3CT%3CT%3CT%3CHiddenType%3E%3E%3E%3E%3E"]' 'impl From<T<T<T<T<HiddenType>>>>> for MyLibType'`; `//@ !has foo/enum.MyLibType.html '//*[@id="impl-HiddenTrait"]' 'impl HiddenTrait for MyLibType'`; `//@ !has foo/struct.T.html '//*[@id="impl-From%3CMyLibType%3E"]' 'impl From<MyLibType> for T<T<T<T<HiddenType>>>>'`.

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

Directive mix: `!has` 4.
Observed generated pages include: `foo/enum.MyLibType.html`, `foo/struct.T.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
