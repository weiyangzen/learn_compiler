# Research: sources/rust/tests/rustdoc-html/inline_cross/doc-reachability-impl-31948-1.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/doc-reachability-impl-31948-1.rs` is a small Rust crate or auxiliary crate named by `doc-reachability-impl-31948-1` with 31 source lines and 18 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/31948.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`.
Public surface under test: `re-export rustdoc_nonreachable_impls::hidden::Wobble`, `re-export rustdoc_nonreachable_impls::Bark`, `re-export rustdoc_nonreachable_impls::Woof`.
Rustdoc-test directives: !has=6, aux-build:rustdoc-nonreachable-impls.rs=1, build-aux-docs=1, has=9, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-nonreachable-impls.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has foobar/struct.Wobble.html`; `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'Bark for'`; `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'Woof for'`.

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

Directive mix: `!has` 6, `aux-build:rustdoc-nonreachable-impls.rs` 1, `build-aux-docs` 1, `has` 9, `ignore-cross-compile` 1.
Observed generated pages include: `foobar/struct.Wobble.html`, `foobar/trait.Bark.html`, `foobar/trait.Woof.html`, `foobar/trait.Bar.html`, `foobar/trait.Qux.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
