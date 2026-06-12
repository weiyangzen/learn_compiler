# Research: sources/rust/tests/rustdoc-html/inline_cross/implementors-js.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/implementors-js.rs` is a small Rust crate or auxiliary crate named by `implementors-js` with 26 source lines and 10 rustdoc test directives.

Source comments/doc comments identify the local concern as: When re-exporting this trait, the HTML will be inlined, / but, vitally, the JavaScript will be located only at the / one canonical path..

## Important APIs/Data Structures

Public surface under test: `struct OtherStruct`, `re-export implementors_inline::prelude::MyTrait`.
Implementation blocks under test: `impl MyTrait for OtherStruct`.
Rustdoc-test directives: !has=2, aux-build:implementors_inline.rs=1, build-aux-docs=1, has=5, ignore-cross-compile=1.
Representative checks: `//@ aux-build:implementors_inline.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ !has trait.impl/implementors_js/trait.MyTrait.js`; `//@ has trait.impl/implementors_inline/my_trait/trait.MyTrait.js`; `//@ !has trait.impl/implementors_inline/prelude/trait.MyTrait.js`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:implementors_inline.rs`
- `//@ ignore-cross-compile`
- `extern crate implementors_inline`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 2, `aux-build:implementors_inline.rs` 1, `build-aux-docs` 1, `has` 5, `ignore-cross-compile` 1.
Observed generated pages include: `implementors_inline/my_trait/trait.MyTrait.html`, `implementors_js/trait.MyTrait.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
