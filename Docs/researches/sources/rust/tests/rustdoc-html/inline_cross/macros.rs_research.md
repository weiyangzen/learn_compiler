# Research: sources/rust/tests/rustdoc-html/inline_cross/macros.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/macros.rs` is a small Rust crate or auxiliary crate named by `macros` with 18 source lines and 9 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(macro_test)]`, `#![crate_name = "foo"]`.
Public surface under test: `re-export macros::my_macro`.
Rustdoc-test directives: aux-build:macros.rs=1, build-aux-docs=1, has=7.
Representative checks: `//@ aux-build:macros.rs`; `//@ build-aux-docs`; `//@ has foo/index.html '//dt/span[@class="stab deprecated"]' Deprecated`; `//@ has - '//dt/span[@class="stab unstable"]' Experimental`; `//@ has foo/macro.my_macro.html`; `//@ has - '//*[@class="docblock"]' 'docs for my_macro'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:macros.rs`
- `extern crate macros`
- unstable feature gate `macro_test`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:macros.rs` 1, `build-aux-docs` 1, `has` 7.
Observed generated pages include: `foo/index.html`, `foo/macro.my_macro.html`, `../src/macros/macros.rs.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
