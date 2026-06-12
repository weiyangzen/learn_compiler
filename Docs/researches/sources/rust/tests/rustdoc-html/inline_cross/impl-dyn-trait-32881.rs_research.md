# Research: sources/rust/tests/rustdoc-html/inline_cross/impl-dyn-trait-32881.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/impl-dyn-trait-32881.rs` is a small Rust crate or auxiliary crate named by `impl-dyn-trait-32881` with 15 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/32881.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`.
Public surface under test: `re-export rustdoc_trait_object_impl::Bar`.
Rustdoc-test directives: aux-build:rustdoc-trait-object-impl.rs=1, build-aux-docs=1, has=3, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-trait-object-impl.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has foobar/trait.Bar.html`; `//@ has - '//h3[@class="code-header"]' "impl<'a> dyn Bar"`; `//@ has - '//h3[@class="code-header"]' "impl<'a> Debug for dyn Bar"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:rustdoc-trait-object-impl.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_trait_object_impl`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:rustdoc-trait-object-impl.rs` 1, `build-aux-docs` 1, `has` 3, `ignore-cross-compile` 1.
Observed generated pages include: `foobar/trait.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
