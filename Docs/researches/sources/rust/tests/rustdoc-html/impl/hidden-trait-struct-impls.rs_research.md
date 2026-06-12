# Research: sources/rust/tests/rustdoc-html/impl/hidden-trait-struct-impls.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/hidden-trait-struct-impls.rs` is a small Rust crate or auxiliary crate named by `hidden-trait-struct-impls` with 23 source lines and 5 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`.
Public surface under test: `struct Bar`, `trait Foo`, `trait Bam`.
Implementation blocks under test: `impl Foo for Bar`, `impl Dark for Bar`, `impl Bam for Bar`, `impl Bam for Hidden`.
Rustdoc-test directives: !has=3, has=2.
Representative checks: `//@ !has foo/struct.Bar.html '//*[@id="impl-Foo-for-Bar"]' 'impl Foo for Bar'`; `//@ !has foo/struct.Bar.html '//*[@id="impl-Dark-for-Bar"]' 'impl Dark for Bar'`; `//@ has foo/struct.Bar.html '//*[@id="impl-Bam-for-Bar"]' 'impl Bam for Bar'`; `//@ has foo/trait.Bam.html '//*[@id="implementors-list"]' 'impl Bam for Bar'`; `//@ !has foo/trait.Bam.html '//*[@id="implementors-list"]' 'impl Bam for Hidden'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `!has` 3, `has` 2.
Observed generated pages include: `foo/struct.Bar.html`, `foo/trait.Bam.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
