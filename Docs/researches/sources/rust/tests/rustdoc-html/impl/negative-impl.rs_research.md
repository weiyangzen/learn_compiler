# Research: sources/rust/tests/rustdoc-html/impl/negative-impl.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/negative-impl.rs` is a small Rust crate or auxiliary crate named by `negative-impl` with 15 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: "impl !Send for Alpha" / impl<B> !Send for Bravo<B>".

## Important APIs/Data Structures

Crate/item attributes: `#![feature(negative_impls)]`.
Public surface under test: `struct Alpha`, `struct Bravo`.
Implementation blocks under test: `impl !Send for Alpha`, `impl !Send for Bravo<B>`.
Rustdoc-test directives: matches=4.
Representative checks: `//@ matches negative_impl/struct.Alpha.html '//pre' "pub struct Alpha"`; `//@ matches negative_impl/struct.Bravo.html '//pre' "pub struct Bravo<B>"`; `//@ matches negative_impl/struct.Alpha.html '//*[@class="impl"]//h3[@class="code-header"]' \`; `//@ matches negative_impl/struct.Bravo.html '//*[@class="impl"]//h3[@class="code-header"]' "\`.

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

Directive mix: `matches` 4.
Observed generated pages include: `negative_impl/struct.Alpha.html`, `negative_impl/struct.Bravo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
