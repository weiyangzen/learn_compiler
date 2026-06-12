# Research: sources/rust/tests/rustdoc-html/doc-hidden-crate.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-hidden-crate.rs` is a small Rust crate or auxiliary crate named by `doc-hidden-crate` with 28 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for <https://github.com/rust-lang/rust/issues/126796>. / `doc(hidden)` should still be able to hide extern crates, only the local crates / cannot be hidden because we still need to generate its `index.html` file. / First we check that the page contains the crate name (`foo`). / But doesn't contain any of the other items..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![doc(hidden)]`, `#[doc(inline)]`, `#[doc(inline)]`, `#[doc(inline)]`, `#[doc(inline)]`.
Public surface under test: `re-export std as other`, `re-export std::marker`, `re-export std::marker::PhantomData`, `re-export crate as myself`.
Rustdoc-test directives: !has=4, has=2.
Representative checks: `//@ has 'foo/index.html'`; `//@ has - '//*' 'foo'`; `//@ !has - '//*' 'other'`; `//@ !has - '//*' 'marker'`; `//@ !has - '//*' 'PhantomData'`; `//@ !has - '//*' 'myself'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 4, `has` 2.
Observed generated pages include: `foo/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
