# Research: sources/rust/tests/rustdoc-html/impl/implementor-stable-version.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/implementor-stable-version.rs` is a small Rust crate or auxiliary crate named by `implementor-stable-version` with 22 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![stable(feature = "bar", since = "3.3.3")]`, `#![crate_name = "foo"]`, `#![feature(staged_api)]`, `#[stable(feature = "bar", since = "3.3.3")]`, `#[stable(feature = "baz", since = "3.3.3")]`, `#[stable(feature = "baz", since = "3.3.3")]`, `#[stable(feature = "foobar", since = "4.4.4")]`, `#[stable(feature = "foobaz", since = "3.3.3")]`.
Public surface under test: `struct Foo`, `trait Bar`, `trait Baz`.
Implementation blocks under test: `impl Bar for Foo`, `impl Baz for Foo`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has foo/trait.Bar.html '//div[@id="implementors-list"]//span[@class="since"]' '4.4.4'`; `//@ has foo/trait.Baz.html '//div[@id="implementors-list"]//span[@class="since"]' '3.3.3'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `staged_api`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 2.
Observed generated pages include: `foo/trait.Bar.html`, `foo/trait.Baz.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
