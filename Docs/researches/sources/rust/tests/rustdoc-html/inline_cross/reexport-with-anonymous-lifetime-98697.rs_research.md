# Research: sources/rust/tests/rustdoc-html/inline_cross/reexport-with-anonymous-lifetime-98697.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/reexport-with-anonymous-lifetime-98697.rs` is a small Rust crate or auxiliary crate named by `reexport-with-anonymous-lifetime-98697` with 19 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: When reexporting a function with a HRTB with anonymous lifetimes, / make sure the anonymous lifetimes are not rendered. / https://github.com/rust-lang/rust/issues/98697.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `re-export reexport_with_anonymous_lifetime_98697::repro`, `re-export reexport_with_anonymous_lifetime_98697::Extra`.
Rustdoc-test directives: !has=2, aux-build:reexport-with-anonymous-lifetime-98697.rs=1, has=2, ignore-cross-compile=1.
Representative checks: `//@ aux-build:reexport-with-anonymous-lifetime-98697.rs`; `//@ ignore-cross-compile`; `//@ has foo/fn.repro.html '//pre[@class="rust item-decl"]/code' 'fn repro<F>()where F: Fn(&str)'`; `//@ !has foo/fn.repro.html '//pre[@class="rust item-decl"]/code' 'for<'`; `//@ has foo/struct.Extra.html '//div[@id="trait-implementations-list"]//h3[@class="code-header"]' 'impl MyTrait<&Extra> for Extra'`; `//@ !has foo/struct.Extra.html '//div[@id="trait-implementations-list"]//h3[@class="code-header"]' 'impl<'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:reexport-with-anonymous-lifetime-98697.rs`
- `//@ ignore-cross-compile`
- `extern crate reexport_with_anonymous_lifetime_98697`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 2, `aux-build:reexport-with-anonymous-lifetime-98697.rs` 1, `has` 2, `ignore-cross-compile` 1.
Observed generated pages include: `foo/fn.repro.html`, `foo/struct.Extra.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
