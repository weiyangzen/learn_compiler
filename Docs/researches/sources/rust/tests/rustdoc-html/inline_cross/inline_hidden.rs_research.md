# Research: sources/rust/tests/rustdoc-html/inline_cross/inline_hidden.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/inline_hidden.rs` is a small Rust crate or auxiliary crate named by `inline-hidden` with 27 source lines and 11 rustdoc test directives.

Source comments/doc comments identify the local concern as: Ensures this item is not inlined. / Even if the foreign item has `doc(hidden)`, we should be able to inline it. / Even with this import, we should not see `Foo`..

## Important APIs/Data Structures

Crate/item attributes: `#[doc(no_inline)]`, `#[doc(inline)]`.
Public surface under test: `function foo`, `re-export rustdoc_hidden::Foo`, `re-export rustdoc_hidden::Foo as Inlined`, `re-export rustdoc_hidden::*`.
Rustdoc-test directives: !has=2, aux-build:rustdoc-hidden.rs=1, build-aux-docs=1, count=1, has=5, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-hidden.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has inline_hidden/index.html`; `//@ !has - '//*[@id="reexport.Foo"]/code' 'pub use rustdoc_hidden::Foo;'`; `//@ has - '//dt/a[@class="struct"]' 'Inlined'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:rustdoc-hidden.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_hidden`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 2, `aux-build:rustdoc-hidden.rs` 1, `build-aux-docs` 1, `count` 1, `has` 5, `ignore-cross-compile` 1.
Observed generated pages include: `inline_hidden/index.html`, `inline_hidden/fn.foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
