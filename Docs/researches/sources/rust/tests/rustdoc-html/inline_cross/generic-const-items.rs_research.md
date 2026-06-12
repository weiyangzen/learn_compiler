# Research: sources/rust/tests/rustdoc-html/inline_cross/generic-const-items.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/generic-const-items.rs` is a small Rust crate or auxiliary crate named by `generic-const-items` with 27 source lines and 9 rustdoc test directives.

Source comments/doc comments identify the local concern as: "pub const K<'a, T: 'a + Copy, const N: usize>: Option<[T; N]> \ / String: From<T>;" / "const C<'a>: &'a T \ / T: 'a + Eq" / "const C<'a>: &'a str = \"C\" \.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `constant K`, `re-export generic_const_items::K`, `re-export generic_const_items::Trait`, `re-export generic_const_items::Implementor`.
Rustdoc-test directives: aux-crate:generic_const_items=generic-const-items.rs=1, edition:2021=1, has=7.
Representative checks: `//@ aux-crate:generic_const_items=generic-const-items.rs`; `//@ edition:2021`; `//@ has 'user/constant.K.html'`; `//@ has - '//*[@class="rust item-decl"]//code' \`; `//@ has user/trait.Trait.html`; `//@ has - '//*[@id="associatedconstant.C"]' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-crate:generic_const_items=generic-const-items.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:generic_const_items=generic-const-items.rs` 1, `edition:2021` 1, `has` 7.
Observed generated pages include: `user/constant.K.html`, `user/trait.Trait.html`, `user/struct.Implementor.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
