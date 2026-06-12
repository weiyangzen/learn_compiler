# Research: sources/rust/tests/rustdoc-html/inline_cross/early-late-bound-lifetime-params.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/early-late-bound-lifetime-params.rs` is a small Rust crate or auxiliary crate named by `early-late-bound-lifetime-params` with 18 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: Check that we correctly render late-bound lifetime params in source order / even if early-bound generic params are present. / For context, at the time of writing early- and late-bound params are stored / separately in rustc and therefore rustdoc needs to manually merge them..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "usr"]`.
Public surface under test: `re-export dep::f`, `re-export dep::Ty`.
Rustdoc-test directives: aux-crate:dep=early-late-bound-lifetime-params.rs=1, edition:2021=1, has=4.
Representative checks: `//@ aux-crate:dep=early-late-bound-lifetime-params.rs`; `//@ edition:2021`; `//@ has usr/fn.f.html`; `//@ has - '//pre[@class="rust item-decl"]' "fn f<'a, 'b, 'c, 'd, T, const N: usize>(_: impl Copy)"`; `//@ has usr/struct.Ty.html`; `//@ has - '//*[@id="method.f"]' "fn f<'a, 'b, 'c, 'd, T, const N: usize>(_: impl Copy)"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-crate:dep=early-late-bound-lifetime-params.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:dep=early-late-bound-lifetime-params.rs` 1, `edition:2021` 1, `has` 4.
Observed generated pages include: `usr/fn.f.html`, `usr/struct.Ty.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
