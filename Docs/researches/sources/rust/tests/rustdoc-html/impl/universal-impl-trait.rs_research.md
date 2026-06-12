# Research: sources/rust/tests/rustdoc-html/impl/universal-impl-trait.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/universal-impl-trait.rs` is a small Rust crate or auxiliary crate named by `universal-impl-trait` with 56 source lines and 20 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function foo`, `function bar`, `function baz`, `function qux`, `function much_universe`, `struct S`, `trait Trait`.
Implementation blocks under test: `impl S<T>`, `impl Trait for S<T>`.
Rustdoc-test directives: has=5, hasraw=5, matchesraw=10.
Representative checks: `//@ has foo/fn.foo.html`; `//@ has - //pre 'foo('`; `//@ matchesraw - '_x: impl <a class="trait" href="[^"]+/trait\.Clone\.html"'`; `//@ matchesraw - '_z: .+impl.+trait\.Copy\.html.+, impl.+trait\.Clone\.html'`; `//@ has foo/trait.Trait.html`; `//@ hasraw - 'method</a>('`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use std::io::Read`
- `use std::borrow::Borrow`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 5, `hasraw` 5, `matchesraw` 10.
Observed generated pages include: `foo/fn.foo.html`, `foo/trait.Trait.html`, `foo/struct.S.html`, `foo/fn.much_universe.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
