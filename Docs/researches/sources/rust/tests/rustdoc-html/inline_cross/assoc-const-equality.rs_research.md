# Research: sources/rust/tests/rustdoc-html/inline_cross/assoc-const-equality.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/assoc-const-equality.rs` is a small Rust crate or auxiliary crate named by `assoc-const-equality` with 9 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export assoc_const_equality::accept`.
Rustdoc-test directives: aux-crate:assoc_const_equality=assoc-const-equality.rs=1, edition:2021=1, has=2.
Representative checks: `//@ aux-crate:assoc_const_equality=assoc-const-equality.rs`; `//@ edition:2021`; `//@ has user/fn.accept.html`; `//@ has - '//pre[@class="rust item-decl"]' 'fn accept(_: impl Trait<K = 0>)'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-crate:assoc_const_equality=assoc-const-equality.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:assoc_const_equality=assoc-const-equality.rs` 1, `edition:2021` 1, `has` 2.
Observed generated pages include: `user/fn.accept.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
