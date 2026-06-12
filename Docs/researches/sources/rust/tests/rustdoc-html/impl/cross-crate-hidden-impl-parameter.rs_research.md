# Research: sources/rust/tests/rustdoc-html/impl/cross-crate-hidden-impl-parameter.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/cross-crate-hidden-impl-parameter.rs` is a small Rust crate or auxiliary crate named by `cross-crate-hidden-impl-parameter` with 36 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: Issue #86448: test for cross-crate `doc(hidden)`.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct T`, `enum MyLibType`, `re-export ::cross_crate_hidden_impl_parameter::{HiddenType, HiddenTrait}`.
Implementation blocks under test: `impl From<HiddenType> for MyLibType`, `impl From<T<T<T<T<HiddenType>>>>> for MyLibType`, `impl HiddenTrait for MyLibType`, `impl From<MyLibType> for T<T<T<T<HiddenType>>>>`.
Rustdoc-test directives: !has=4, aux-build:cross-crate-hidden-impl-parameter.rs=1.
Representative checks: `//@ aux-build:cross-crate-hidden-impl-parameter.rs`; `//@ !has foo/enum.MyLibType.html '//*[@id="impl-From%3CHiddenType%3E"]' 'impl From<HiddenType> for MyLibType'`; `//@ !has foo/enum.MyLibType.html '//*[@id="impl-From%3CT%3CT%3CT%3CT%3CHiddenType%3E%3E%3E%3E%3E"]' 'impl From<T<T<T<T<HiddenType>>>>> for MyLibType'`; `//@ !has foo/enum.MyLibType.html '//*[@id="impl-HiddenTrait"]' 'impl HiddenTrait for MyLibType'`; `//@ !has foo/struct.T.html '//*[@id="impl-From%3CMyLibType%3E"]' 'impl From<MyLibType> for T<T<T<T<HiddenType>>>>'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:cross-crate-hidden-impl-parameter.rs`
- `extern crate cross_crate_hidden_impl_parameter`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `!has` 4, `aux-build:cross-crate-hidden-impl-parameter.rs` 1.
Observed generated pages include: `foo/enum.MyLibType.html`, `foo/struct.T.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
