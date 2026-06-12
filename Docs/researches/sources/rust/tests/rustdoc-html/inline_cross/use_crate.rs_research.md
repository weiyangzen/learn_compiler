# Research: sources/rust/tests/rustdoc-html/inline_cross/use_crate.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/use_crate.rs` is a small Rust crate or auxiliary crate named by `use-crate` with 28 source lines and 14 rustdoc test directives.

Source comments/doc comments identify the local concern as: During the buildup to Rust 2018, rustdoc would eagerly inline `pub use some_crate;` as if it / were a module, so we changed it to make `pub use`ing crate roots remain as a `pub use` statement / in docs... unless you added `#[doc(inline)]`..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "local"]`, `#[doc(inline)]`.
Public surface under test: `re-export some_crate`, `re-export use_crate' pub use use_crate`, `re-export use_crate::asdf`, `re-export use_crate_2`.
Rustdoc-test directives: !has-dir=1, aux-build:use_crate.rs=1, aux-build:use_crate_2.rs=1, build-aux-docs=1, compile-flags:--extern=1, edition:2018=1, has=6, has-dir=2.
Representative checks: `//@ aux-build:use_crate.rs`; `//@ aux-build:use_crate_2.rs`; `//@ build-aux-docs`; `//@ edition:2018`; `//@ compile-flags:--extern use_crate --extern use_crate_2`; `//@ !has-dir local/use_crate`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:use_crate.rs`
- `//@ aux-build:use_crate_2.rs`
- `//@ edition:2018`
- `//@ compile-flags:--extern use_crate --extern use_crate_2`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has-dir` 1, `aux-build:use_crate.rs` 1, `aux-build:use_crate_2.rs` 1, `build-aux-docs` 1, `compile-flags:--extern` 1, `edition:2018` 1, `has` 6, `has-dir` 2.
Observed generated pages include: `local/index.html`, `local/asdf/index.html`, `asdf/index.html`, `local/use_crate_2/index.html`, `use_crate_2/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
