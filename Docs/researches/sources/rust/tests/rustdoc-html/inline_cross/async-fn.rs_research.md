# Research: sources/rust/tests/rustdoc-html/inline_cross/async-fn.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/async-fn.rs` is a small Rust crate or auxiliary crate named by `async-fn` with 20 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for issue #115760. / Check that we render the correct return type of free and / associated async functions reexported from external crates..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export async_fn::load`, `re-export async_fn::Load`, `re-export async_fn::Loader`.
Rustdoc-test directives: aux-crate:async_fn=async-fn.rs=1, edition:=1, has=6.
Representative checks: `//@ aux-crate:async_fn=async-fn.rs`; `//@ edition: 2021`; `//@ has user/fn.load.html`; `//@ has - '//pre[@class="rust item-decl"]' "pub async fn load() -> i32"`; `//@ has user/trait.Load.html`; `//@ has - '//*[@id="tymethod.run"]' 'async fn run(&self) -> i32'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-crate:async_fn=async-fn.rs`
- `//@ edition: 2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:async_fn=async-fn.rs` 1, `edition:` 1, `has` 6.
Observed generated pages include: `user/fn.load.html`, `user/trait.Load.html`, `user/struct.Loader.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
