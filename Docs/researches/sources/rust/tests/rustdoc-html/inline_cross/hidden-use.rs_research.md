# Research: sources/rust/tests/rustdoc-html/inline_cross/hidden-use.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/hidden-use.rs` is a small Rust crate or auxiliary crate named by `hidden-use` with 13 source lines and 7 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(hidden)]`.
Public surface under test: `re-export rustdoc_hidden::Bar`.
Rustdoc-test directives: !has=1, !hasraw=2, aux-build:rustdoc-hidden.rs=1, build-aux-docs=1, has=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-hidden.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has hidden_use/index.html`; `//@ !hasraw - 'rustdoc_hidden'`; `//@ !hasraw - 'Bar'`.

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

Directive mix: `!has` 1, `!hasraw` 2, `aux-build:rustdoc-hidden.rs` 1, `build-aux-docs` 1, `has` 1, `ignore-cross-compile` 1.
Observed generated pages include: `hidden_use/index.html`, `hidden_use/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
