# Research: sources/rust/tests/rustdoc-html/inline_cross/impl-sized.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/impl-sized.rs` is a small Rust crate or auxiliary crate named by `impl-sized` with 28 source lines and 12 rustdoc test directives.

Source comments/doc comments identify the local concern as: "sized_outlives<'a>(x: impl Sized + 'a) -> impl Sized + 'a" / "debug_maybe_sized(x: &(impl Debug + ?Sized)) -> &(impl Debug + ?Sized)" / "maybe_sized_outlives<'t>(x: &(impl ?Sized + 't)) -> &(impl ?Sized + 't)".

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export impl_sized::sized`, `re-export impl_sized::sized_outlives`, `re-export impl_sized::maybe_sized`, `re-export impl_sized::debug_maybe_sized`, `re-export impl_sized::maybe_sized_outlives`.
Rustdoc-test directives: aux-crate:impl_sized=impl-sized.rs=1, edition:2021=1, has=10.
Representative checks: `//@ aux-crate:impl_sized=impl-sized.rs`; `//@ edition:2021`; `//@ has user/fn.sized.html`; `//@ has - '//pre[@class="rust item-decl"]' "sized(x: impl Sized) -> impl Sized"`; `//@ has user/fn.sized_outlives.html`; `//@ has - '//pre[@class="rust item-decl"]' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-crate:impl_sized=impl-sized.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:impl_sized=impl-sized.rs` 1, `edition:2021` 1, `has` 10.
Observed generated pages include: `user/fn.sized.html`, `user/fn.sized_outlives.html`, `user/fn.maybe_sized.html`, `user/fn.debug_maybe_sized.html`, `user/fn.maybe_sized_outlives.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
