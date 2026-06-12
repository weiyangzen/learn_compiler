# Research: sources/rust/tests/rustdoc-html/impl/hidden-impls.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/hidden-impls.rs` is a small Rust crate or auxiliary crate named by `hidden-impls` with 18 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[derive(Clone)]`, `#[doc(hidden)]`.
Public surface under test: `struct Foo`, `module __hidden`, `re-export hidden::Foo`, `re-export std::clone::Clone`.
Rustdoc-test directives: !hasraw=2, has=2.
Representative checks: `//@ has foo/trait.Clone.html`; `//@ !hasraw - 'Foo'`; `//@ has trait.impl/core/clone/trait.Clone.js`; `//@ !hasraw - 'Foo'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `!hasraw` 2, `has` 2.
Observed generated pages include: `foo/trait.Clone.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
