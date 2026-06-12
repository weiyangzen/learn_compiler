# Research: sources/rust/tests/rustdoc-html/impl/struct-implementations-title.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/struct-implementations-title.rs` is a small Rust crate or auxiliary crate named by `struct-implementations-title` with 10 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Struc`, `constant S`.
Implementation blocks under test: `impl Struc`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has foo/struct.Struc.html`; `//@ has - '//*[@id="main-content"]/h2[@id="implementations"]' "Implementations"`.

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

Directive mix: `has` 2.
Observed generated pages include: `foo/struct.Struc.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
