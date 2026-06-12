# Research: sources/rust/tests/rustdoc-html/inline_cross/macro-vis.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/macro-vis.rs` is a small Rust crate or auxiliary crate named by `macro-vis` with 37 source lines and 15 rustdoc test directives.

Source comments/doc comments identify the local concern as: What it says on the tin..

## Important APIs/Data Structures

Crate/item attributes: `#[macro_use] extern crate qwop;`, `#[doc(inline)]`, `#[doc(hidden)]`, `#[doc(no_inline)]`, `#[macro_export]`.
Public surface under test: `re-export qwop::some_macro`, `re-export qwop::some_macro as renamed_macro`, `re-export qwop::other_macro`, `re-export qwop::super_macro`, `macro this_is_dope`.
Rustdoc-test directives: !has=5, aux-build:macro-vis.rs=1, build-aux-docs=1, has=7, ignore-cross-compile=1.
Representative checks: `//@ aux-build:macro-vis.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has macro_vis/macro.some_macro.html`; `//@ has macro_vis/index.html '//a/@href' 'macro.some_macro.html'`; `//@ has macro_vis/macro.renamed_macro.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:macro-vis.rs`
- `//@ ignore-cross-compile`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 5, `aux-build:macro-vis.rs` 1, `build-aux-docs` 1, `has` 7, `ignore-cross-compile` 1.
Observed generated pages include: `macro_vis/macro.some_macro.html`, `macro_vis/index.html`, `macro.some_macro.html`, `macro_vis/macro.renamed_macro.html`, `macro.renamed_macro.html`, `macro_vis/macro.other_macro.html`, `macro.other_macro.html`, `macro_vis/macro.super_macro.html`, `macro_vis/macro.this_is_dope.html`, `macro.this_is_dope.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
