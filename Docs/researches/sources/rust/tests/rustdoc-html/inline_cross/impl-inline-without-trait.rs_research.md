# Research: sources/rust/tests/rustdoc-html/inline_cross/impl-inline-without-trait.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/impl-inline-without-trait.rs` is a small Rust crate or auxiliary crate named by `impl-inline-without-trait` with 13 source lines and 6 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `re-export impl_inline_without_trait::MyStruct`.
Rustdoc-test directives: aux-build:impl-inline-without-trait.rs=1, build-aux-docs=1, has=3, ignore-cross-compile=1.
Representative checks: `//@ aux-build:impl-inline-without-trait.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has 'foo/struct.MyStruct.html'`; `//@ has - '//*[@id="method.my_trait_method"]' 'fn my_trait_method()'`; `//@ has - '//div[@class="docblock"]' 'docs for my_trait_method'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:impl-inline-without-trait.rs`
- `//@ ignore-cross-compile`
- `extern crate impl_inline_without_trait`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:impl-inline-without-trait.rs` 1, `build-aux-docs` 1, `has` 3, `ignore-cross-compile` 1.
Observed generated pages include: `foo/struct.MyStruct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
