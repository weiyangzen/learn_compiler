# Research: sources/rust/tests/rustdoc-html/impl/impl-disambiguation.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-disambiguation.rs` is a small Rust crate or auxiliary crate named by `impl-disambiguation` with 31 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: "impl Foo for Bar<u8>" / "impl Foo for Bar<u16>" / "impl<'a> Foo for &'a Bar<u8>" / "impl Foo for foo::mod1::Baz" / "impl<'a> Foo for &'a foo::mod2::Baz".

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Bar`, `struct Baz`, `enum Baz`, `trait Foo`, `module mod1`, `module mod2`.
Implementation blocks under test: `impl Foo for Bar<u8>`, `impl Foo for Bar<u16>`, `impl Foo for &'a Bar<u8>`, `impl Foo for mod1::Baz`, `impl Foo for &'a mod2::Baz`.
Rustdoc-test directives: has=5.
Representative checks: `//@ has foo/trait.Foo.html '//*[@id="implementors-list"]//h3[@class="code-header"]' \`; `//@ has foo/trait.Foo.html '//*[@id="implementors-list"]//h3[@class="code-header"]' \`; `//@ has foo/trait.Foo.html '//*[@id="implementors-list"]//h3[@class="code-header"]' \`; `//@ has foo/trait.Foo.html '//*[@id="implementors-list"]//h3[@class="code-header"]' \`; `//@ has foo/trait.Foo.html '//*[@id="implementors-list"]//h3[@class="code-header"]' \`.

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

Directive mix: `has` 5.
Observed generated pages include: `foo/trait.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
