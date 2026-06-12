# Research: sources/rust/tests/rustdoc-html/inline_cross/doc-auto-cfg.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/doc-auto-cfg.rs` is a small Rust crate or auxiliary crate named by `doc-auto-cfg` with 54 source lines and 13 rustdoc test directives.

Source comments/doc comments identify the local concern as: Test that `doc(auto_cfg)` works with inlined cross-crate re-exports. / The cfg is on the reexported item. / issue: <https://github.com/rust-lang/rust/issues/141301> / 'Available on extension only.' / Indeed, this reexport doesn't have a cfg badge!.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#![crate_name = "it"]`, `#[cfg(feature = "extra")]`, `#[cfg(feature = "addon")]`.
Public surface under test: `module pre`, `module post`, `re-export doc_auto_cfg::*`, `re-export doc_auto_cfg::compute as calculate`, `re-export doc_auto_cfg::Type as Kind`, `re-export doc_auto_cfg::Type as Addon`.
Rustdoc-test directives: !has=1, aux-build:=1, compile-flags:=1, has=10.
Representative checks: `//@ compile-flags: --cfg feature="extra" --cfg feature="addon"`; `//@ aux-build: doc-auto-cfg.rs`; `//@ has 'it/pre/index.html' '//*[@class="stab portability"]' 'extension'`; `//@ has 'it/pre/fn.compute.html' '//*[@class="stab portability"]' \`; `//@ !has 'it/pre/fn.calculate.html' '//*[@class="stab portability"]' \`; `//@ has 'it/pre/struct.Kind.html' '//*[@id="method.transform"]' ''`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ compile-flags: --cfg feature="extra" --cfg feature="addon"`
- `//@ aux-build: doc-auto-cfg.rs`
- `extern crate doc_auto_cfg`
- unstable feature gate `doc_cfg`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 1, `aux-build:` 1, `compile-flags:` 1, `has` 10.
Observed generated pages include: `it/pre/index.html`, `it/pre/fn.compute.html`, `it/pre/fn.calculate.html`, `it/pre/struct.Kind.html`, `it/post/index.html`, `it/post/struct.Type.html`, `it/post/fn.compute.html`, `it/post/struct.Addon.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
