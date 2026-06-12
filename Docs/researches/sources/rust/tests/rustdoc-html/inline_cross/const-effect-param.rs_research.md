# Research: sources/rust/tests/rustdoc-html/inline_cross/const-effect-param.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/const-effect-param.rs` is a small Rust crate or auxiliary crate named by `const-effect-param` with 30 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for issue #116629. / Check that we don't render host effect parameters & arguments. / Don't render the host param on `load` and the host arg `host` passed to `Resource`. / R: Resource" / Don't render the host arg `true` passed to `Resource`..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `constant fn`, `re-export const_effect_param::load`, `re-export const_effect_param::lock`, `re-export const_effect_param::clash`.
Rustdoc-test directives: aux-crate:const_effect_param=const-effect-param.rs=1, edition:=1, has=6.
Representative checks: `//@ aux-crate:const_effect_param=const-effect-param.rs`; `//@ edition: 2021`; `//@ has user/fn.load.html`; `//@ has - '//pre[@class="rust item-decl"]' "pub const fn load<R>() -> i32\`; `//@ has user/fn.lock.html`; `//@ has - '//pre[@class="rust item-decl"]' "pub const fn lock<R>()\`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-crate:const_effect_param=const-effect-param.rs`
- `//@ edition: 2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:const_effect_param=const-effect-param.rs` 1, `edition:` 1, `has` 6.
Observed generated pages include: `user/fn.load.html`, `user/fn.lock.html`, `user/fn.clash.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
