# Research: sources/rust/tests/rustdoc-html/inline_cross/default-generic-args.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/default-generic-args.rs` is a small Rust crate or auxiliary crate named by `default-generic-args` with 115 source lines and 52 rustdoc test directives.

Source comments/doc comments identify the local concern as: Check that we consider regions: / Check that we handle higher-ranked regions correctly: / Check that we don't conflate distinct universially quantified regions (#1): / Check that we don't conflate distinct universially quantified regions (#2): / Demonstrates that we currently don't elide generic arguments that are alpha-equivalent to their.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export default_generic_args::BoxedStr`, `re-export default_generic_args::IntMap`, `re-export default_generic_args::T0`, `re-export default_generic_args::T1`, `re-export default_generic_args::T2`, `re-export default_generic_args::T3`, `re-export default_generic_args::C0`, `re-export default_generic_args::C1`, `re-export default_generic_args::C2`, `re-export default_generic_args::R0`, `re-export default_generic_args::R1`, `re-export default_generic_args::R2`, `re-export default_generic_args::H0`, `re-export default_generic_args::H1`, `re-export default_generic_args::H2`, `re-export default_generic_args::P0`, `re-export default_generic_args::P1`, `re-export default_generic_args::P2`, `re-export default_generic_args::A0`, `re-export default_generic_args::A1`.
Rustdoc-test directives: aux-crate:default_generic_args=default-generic-args.rs=1, edition:2021=1, has=50.
Representative checks: `//@ aux-crate:default_generic_args=default-generic-args.rs`; `//@ edition:2021`; `//@ has user/type.BoxedStr.html`; `//@ has - '//*[@class="rust item-decl"]//code' "Box<str>"`; `//@ has user/type.IntMap.html`; `//@ has - '//*[@class="rust item-decl"]//code' "HashMap<i64, u64>"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-crate:default_generic_args=default-generic-args.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:default_generic_args=default-generic-args.rs` 1, `edition:2021` 1, `has` 50.
Observed generated pages include: `user/type.BoxedStr.html`, `user/type.IntMap.html`, `user/type.T0.html`, `user/type.T1.html`, `user/type.T2.html`, `user/type.T3.html`, `user/type.C0.html`, `user/type.C1.html`, `user/type.C2.html`, `user/type.R0.html`, `user/type.R1.html`, `user/type.R2.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
