# Research: sources/rust/tests/rustdoc-html/impl/impl-associated-items-order.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-associated-items-order.rs` is a small Rust crate or auxiliary crate named by `impl-associated-items-order` with 43 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that impl associated items always follow this order: / 3. Functions / 'pub fn foo()' / 'pub const X: u8 = 12' / 'pub type Y = u8'.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(inherent_associated_types)]`, `#![allow(incomplete_features)]`, `#![crate_name = "foo"]`.
Public surface under test: `function foo`, `struct Bar`, `trait Foo`, `type alias Y`, `constant X`.
Implementation blocks under test: `impl Bar`, `impl Foo for Bar`.
Rustdoc-test directives: has=7.
Representative checks: `//@ has 'foo/struct.Bar.html'`; `//@ has - '//*[@id="implementations-list"]//*[@class="impl-items"]/section[3]/h4' \`; `//@ has - '//*[@id="implementations-list"]//*[@class="impl-items"]/section[1]/h4' \`; `//@ has - '//*[@id="implementations-list"]//*[@class="impl-items"]/section[2]/h4' \`; `//@ has - '//*[@id="trait-implementations-list"]//*[@class="impl-items"]/section[2]/h4' \`; `//@ has - '//*[@id="trait-implementations-list"]//*[@class="impl-items"]/section[1]/h4' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `inherent_associated_types`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 7.
Observed generated pages include: `foo/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
