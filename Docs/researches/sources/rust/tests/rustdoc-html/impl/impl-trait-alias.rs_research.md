# Research: sources/rust/tests/rustdoc-html/impl/impl-trait-alias.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-trait-alias.rs` is a small Rust crate or auxiliary crate named by `impl-trait-alias` with 15 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: debug type / debug function.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(type_alias_impl_trait)]`.
Public surface under test: `function foo`, `type alias Foo`.
Implementation blocks under test: `impl MyTrait for i32`.
Rustdoc-test directives: hasraw=2.
Representative checks: `//@ hasraw impl_trait_alias/type.Foo.html 'Foo'`; `//@ hasraw impl_trait_alias/fn.foo.html 'foo'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `type_alias_impl_trait`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `hasraw` 2.
Observed generated pages include: `impl_trait_alias/type.Foo.html`, `impl_trait_alias/fn.foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
