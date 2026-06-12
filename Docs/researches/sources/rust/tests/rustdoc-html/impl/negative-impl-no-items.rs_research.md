# Research: sources/rust/tests/rustdoc-html/impl/negative-impl-no-items.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/negative-impl-no-items.rs` is a small Rust crate or auxiliary crate named by `negative-impl-no-items` with 27 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that negative impls don't have items listed inside them. / We check the full path to ensure there is no `<details>` element. / 'impl !Iterator for Thing' / This struct will allow us to compare both paths. / 'impl Iterator for Witness'.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(negative_impls)]`, `#![crate_name = "foo"]`.
Public surface under test: `struct Thing`, `struct Witness`.
Implementation blocks under test: `impl !Iterator for Thing`, `impl Iterator for Witness`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has 'foo/struct.Thing.html'`; `//@ has - '//div[@id="trait-implementations-list"]/section[@id="impl-Iterator-for-Thing"]/h3' \`; `//@ has 'foo/struct.Witness.html'`; `//@ has - '//div[@id="trait-implementations-list"]/details//section[@id="impl-Iterator-for-Witness"]/h3' \`.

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

Directive mix: `has` 4.
Observed generated pages include: `foo/struct.Thing.html`, `foo/struct.Witness.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
