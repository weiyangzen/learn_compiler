# Research: sources/rust/tests/rustdoc-html/inline_cross/impl_trait.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/impl_trait.rs` is a small Rust crate or auxiliary crate named by `impl-trait` with 40 source lines and 25 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `function func`, `function method`, `re-export impl_trait_aux::func`, `re-export impl_trait_aux::func2`, `re-export impl_trait_aux::func3`, `re-export impl_trait_aux::func4`, `re-export impl_trait_aux::func5`, `re-export impl_trait_aux::Foo`.
Rustdoc-test directives: !has=5, aux-build:impl_trait_aux.rs=1, edition:2018=1, has=18.
Representative checks: `//@ aux-build:impl_trait_aux.rs`; `//@ edition:2018`; `//@ has impl_trait/fn.func.html`; `//@ has - '//pre[@class="rust item-decl"]' "pub fn func<'a>(_x: impl Clone + Into<Vec<u8>> + 'a)"`; `//@ !has - '//pre[@class="rust item-decl"]' 'where'`; `//@ has impl_trait/fn.func2.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:impl_trait_aux.rs`
- `//@ edition:2018`
- `extern crate impl_trait_aux`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `!has` 5, `aux-build:impl_trait_aux.rs` 1, `edition:2018` 1, `has` 18.
Observed generated pages include: `impl_trait/fn.func.html`, `impl_trait/fn.func2.html`, `impl_trait/fn.func3.html`, `impl_trait/fn.func4.html`, `impl_trait/fn.func5.html`, `impl_trait/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
