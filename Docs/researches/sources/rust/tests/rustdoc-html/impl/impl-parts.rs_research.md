# Research: sources/rust/tests/rustdoc-html/impl/impl-parts.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-parts.rs` is a small Rust crate or auxiliary crate named by `impl-parts` with 13 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: "impl<T> !AnAutoTrait for Foo<T>where T: Sync + Clone," / "impl<T> !AnAutoTrait for Foo<T>where T: Sync + Clone,".

## Important APIs/Data Structures

Crate/item attributes: `#![feature(negative_impls)]`, `#![feature(auto_traits)]`.
Public surface under test: `struct Foo`, `trait AnAutoTrait`.
Implementation blocks under test: `impl !AnAutoTrait for Foo<T> where T: Sync`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has impl_parts/struct.Foo.html '//*[@class="impl"]//h3[@class="code-header"]' \`; `//@ has impl_parts/trait.AnAutoTrait.html '//*[@id="implementors-list"]//h3[@class="code-header"]' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `negative_impls`
- unstable feature gate `auto_traits`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 2.
Observed generated pages include: `impl_parts/struct.Foo.html`, `impl_parts/trait.AnAutoTrait.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
