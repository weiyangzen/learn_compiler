# Research: sources/rust/tests/rustdoc-html/inline_cross/assoc-items.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/assoc-items.rs` is a small Rust crate or auxiliary crate named by `assoc-items` with 43 source lines and 34 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function public_method`, `constant PublicConst`, `re-export assoc_items::MyStruct`, `re-export assoc_items::MyTrait`.
Rustdoc-test directives: !hasraw=2, aux-build:assoc-items.rs=1, build-aux-docs=1, has=29, ignore-cross-compile=1.
Representative checks: `//@ aux-build:assoc-items.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has foo/struct.MyStruct.html`; `//@ !hasraw - 'PrivateConst'`; `//@ has - '//*[@id="associatedconstant.PublicConst"]' 'pub const PublicConst: u8'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:assoc-items.rs`
- `//@ ignore-cross-compile`
- `extern crate assoc_items`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!hasraw` 2, `aux-build:assoc-items.rs` 1, `build-aux-docs` 1, `has` 29, `ignore-cross-compile` 1.
Observed generated pages include: `foo/struct.MyStruct.html`, `foo/trait.MyTrait.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
