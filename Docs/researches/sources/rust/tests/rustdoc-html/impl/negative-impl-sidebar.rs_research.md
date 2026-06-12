# Research: sources/rust/tests/rustdoc-html/impl/negative-impl-sidebar.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/negative-impl-sidebar.rs` is a small Rust crate or auxiliary crate named by `negative-impl-sidebar` with 10 source lines and 3 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(negative_impls)]`, `#![crate_name = "foo"]`.
Public surface under test: `struct Foo`.
Implementation blocks under test: `impl !Sync for Foo`.
Rustdoc-test directives: has=3.
Representative checks: `//@ has foo/struct.Foo.html`; `//@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#trait-implementations"]' 'Trait Implementations'`; `//@ has - '//*[@class="sidebar-elems"]//section//a' '!Sync'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `negative_impls`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 3.
Observed generated pages include: `foo/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
