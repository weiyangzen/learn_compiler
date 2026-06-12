# Research: sources/rust/tests/rustdoc-html/impl/trait-impl.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/trait-impl.rs` is a small Rust crate or auxiliary crate named by `trait-impl` with 46 source lines and 13 rustdoc test directives.

Source comments/doc comments identify the local concern as: Some long docs here. / These docs are long enough that a link will be added to the end. / These docs contain a [reference link]. / [reference link]: https://example.com / This code block should not be in the output, but a Read more link should be generated.

## Important APIs/Data Structures

Public surface under test: `struct Struct`, `trait Trait`.
Implementation blocks under test: `impl Trait for Struct`.
Rustdoc-test directives: !has=3, has=10.
Representative checks: `//@ has trait_impl/struct.Struct.html '//*[@id="method.a"]/../../div[@class="docblock"]' 'Some long docs'`; `//@ !has - '//*[@id="method.a"]/../../div[@class="docblock"]' 'link will be added'`; `//@ has - '//*[@id="method.a"]/../../div[@class="docblock"]/a' 'Read more'`; `//@ has - '//*[@id="method.a"]/../../div[@class="docblock"]/a/@href' 'trait.Trait.html#tymethod.a'`; `//@ has - '//*[@id="method.b"]/../../div[@class="docblock"]' 'These docs contain'`; `//@ has - '//*[@id="method.b"]/../../div[@class="docblock"]/a' 'reference link'`.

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

Directive mix: `!has` 3, `has` 10.
Observed generated pages include: `trait_impl/struct.Struct.html`, `trait.Trait.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
