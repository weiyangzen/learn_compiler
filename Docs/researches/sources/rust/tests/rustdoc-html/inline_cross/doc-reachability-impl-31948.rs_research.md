# Research: sources/rust/tests/rustdoc-html/inline_cross/doc-reachability-impl-31948.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/doc-reachability-impl-31948.rs` is a small Rust crate or auxiliary crate named by `doc-reachability-impl-31948` with 33 source lines and 20 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/31948.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`.
Public surface under test: `re-export rustdoc_nonreachable_impls::Foo`, `re-export rustdoc_nonreachable_impls::Bark`, `re-export rustdoc_nonreachable_impls::Woof`.
Rustdoc-test directives: !has=10, aux-build:rustdoc-nonreachable-impls.rs=1, build-aux-docs=1, has=7, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-nonreachable-impls.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has foobar/struct.Foo.html`; `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'Bark for'`; `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'Woof for'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:rustdoc-nonreachable-impls.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_nonreachable_impls`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 10, `aux-build:rustdoc-nonreachable-impls.rs` 1, `build-aux-docs` 1, `has` 7, `ignore-cross-compile` 1.
Observed generated pages include: `foobar/struct.Foo.html`, `foobar/trait.Bark.html`, `foobar/trait.Woof.html`, `foobar/trait.Bar.html`, `foobar/trait.Qux.html`, `foobar/struct.Wibble.html`, `foobar/struct.Wobble.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
