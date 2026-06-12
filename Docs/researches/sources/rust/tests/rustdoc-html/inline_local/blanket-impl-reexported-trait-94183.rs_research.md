# Research: sources/rust/tests/rustdoc-html/inline_local/blanket-impl-reexported-trait-94183.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/blanket-impl-reexported-trait-94183.rs` is a small Rust crate or auxiliary crate named by `blanket-impl-reexported-trait-94183` with 33 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for <https://github.com/rust-lang/rust/issues/94183>. / This test ensures that a publicly re-exported private trait will / appear in the blanket impl list. / https://github.com/rust-lang/rust/issues/94183 / `Another` is publicly re-exported so it should appear in the blanket impl list..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct S`, `trait Actual`, `trait Another`, `re-export actual_sub::{Actual, Another}`.
Implementation blocks under test: `impl Another for T`, `impl Foo for T`, `impl Actual for T`.
Rustdoc-test directives: !has=1, has=3.
Representative checks: `//@ has 'foo/struct.S.html'`; `//@ has - '//*[@id="blanket-implementations-list"]//*[@class="code-header"]' 'impl<T> Another for T'`; `//@ !has - '//*[@id="blanket-implementations-list"]//*[@class="code-header"]' 'impl<T> Foo for T'`; `//@ has - '//*[@id="blanket-implementations-list"]//*[@class="code-header"]' 'impl<T> Actual for T'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `!has` 1, `has` 3.
Observed generated pages include: `foo/struct.S.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
