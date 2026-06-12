# Research: sources/rust/tests/rustdoc-html/impl/manual_impl.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/manual_impl.rs` is a small Rust crate or auxiliary crate named by `manual-impl` with 78 source lines and 21 rustdoc test directives.

Source comments/doc comments identify the local concern as: Docs associated with the trait definition. / Docs associated with the trait a_method definition. / Docs associated with the trait b_method definition. / Docs associated with the trait c_method definition. / There is another line.

## Important APIs/Data Structures

Public surface under test: `struct S1`, `struct S2`, `struct S3`, `trait T`.
Implementation blocks under test: `impl T for S1`, `impl T for S2`, `impl T for S3`.
Rustdoc-test directives: !has=2, has=19.
Representative checks: `//@ has manual_impl/trait.T.html`; `//@ has - '//*[@class="docblock"]' 'Docs associated with the trait definition.'`; `//@ has - '//*[@class="docblock"]' 'Docs associated with the trait a_method definition.'`; `//@ has - '//*[@class="docblock"]' 'Docs associated with the trait b_method definition.'`; `//@ has manual_impl/struct.S1.html '//*[@class="trait"]' 'T'`; `//@ has - '//*[@class="docblock"]' 'Docs associated with the S1 trait implementation.'`.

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

Directive mix: `!has` 2, `has` 19.
Observed generated pages include: `manual_impl/trait.T.html`, `manual_impl/struct.S1.html`, `manual_impl/struct.S2.html`, `manual_impl/struct.S3.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
