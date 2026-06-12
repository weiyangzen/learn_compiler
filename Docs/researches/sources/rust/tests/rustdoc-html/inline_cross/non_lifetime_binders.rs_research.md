# Research: sources/rust/tests/rustdoc-html/inline_cross/non_lifetime_binders.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/non_lifetime_binders.rs` is a small Rust crate or auxiliary crate named by `non-lifetime-binders` with 14 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: T: for<U> Trait<U>".

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export non_lifetime_binders::f`, `re-export non_lifetime_binders::g`.
Rustdoc-test directives: aux-crate:non_lifetime_binders=non_lifetime_binders.rs=1, edition:=1, has=4.
Representative checks: `//@ aux-crate:non_lifetime_binders=non_lifetime_binders.rs`; `//@ edition: 2021`; `//@ has user/fn.f.html`; `//@ has - '//pre[@class="rust item-decl"]' "f(_: impl for<T> Trait<T>)"`; `//@ has user/fn.g.html`; `//@ has - '//pre[@class="rust item-decl"]' "g<T>(_: T)\`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-crate:non_lifetime_binders=non_lifetime_binders.rs`
- `//@ edition: 2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:non_lifetime_binders=non_lifetime_binders.rs` 1, `edition:` 1, `has` 4.
Observed generated pages include: `user/fn.f.html`, `user/fn.g.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
