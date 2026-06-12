# Research: sources/rust/tests/rustdoc-html/inline_cross/doc-hidden-broken-link-28480.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/doc-hidden-broken-link-28480.rs` is a small Rust crate or auxiliary crate named by `doc-hidden-broken-link-28480` with 17 source lines and 9 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/28480.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foobar"]`.
Public surface under test: `re-export rustdoc_hidden_sig::Bar`.
Rustdoc-test directives: !has=2, aux-build:rustdoc-hidden-sig.rs=1, build-aux-docs=1, has=4, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-hidden-sig.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has rustdoc_hidden_sig/struct.Bar.html`; `//@ !has - '//a/@title' 'Hidden'`; `//@ has - '//a' 'u8'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:rustdoc-hidden-sig.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_hidden_sig`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 2, `aux-build:rustdoc-hidden-sig.rs` 1, `build-aux-docs` 1, `has` 4, `ignore-cross-compile` 1.
Observed generated pages include: `rustdoc_hidden_sig/struct.Bar.html`, `foobar/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
