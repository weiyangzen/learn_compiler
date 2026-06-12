# Research: sources/rust/tests/rustdoc-html/inline_cross/cross-glob.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/cross-glob.rs` is a small Rust crate or auxiliary crate named by `cross-glob` with 17 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: This type shadows the glob-imported enum `Shadowed`..

## Important APIs/Data Structures

Crate/item attributes: `#[doc(inline)]`.
Public surface under test: `type alias Shadowed`, `re-export inner::*`.
Rustdoc-test directives: !has=2, aux-build:cross-glob.rs=1, build-aux-docs=1, has=3, ignore-cross-compile=1.
Representative checks: `//@ aux-build:cross-glob.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has cross_glob/struct.SomeStruct.html`; `//@ has cross_glob/fn.some_fn.html`; `//@ !has cross_glob/enum.Shadowed.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:cross-glob.rs`
- `//@ ignore-cross-compile`
- `extern crate inner`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 2, `aux-build:cross-glob.rs` 1, `build-aux-docs` 1, `has` 3, `ignore-cross-compile` 1.
Observed generated pages include: `cross_glob/struct.SomeStruct.html`, `cross_glob/fn.some_fn.html`, `cross_glob/enum.Shadowed.html`, `cross_glob/index.html`, `cross_glob/type.Shadowed.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
