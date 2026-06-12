# Research: sources/rust/tests/rustdoc-html/impl/impl-parts-crosscrate.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-parts-crosscrate.rs` is a small Rust crate or auxiliary crate named by `impl-parts-crosscrate` with 21 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: The output file is html embedded in javascript, so the html tags / aren't stripped by the processing script and we can't check for the / full impl string. Instead, just make sure something from each part / is mentioned..

## Important APIs/Data Structures

Crate/item attributes: `#![feature(negative_impls)]`.
Public surface under test: `struct Bar`.
Implementation blocks under test: `impl !rustdoc_impl_parts_crosscrate::AnAutoTrait for Bar<T> where T: Copy`.
Rustdoc-test directives: aux-build:rustdoc-impl-parts-crosscrate.rs=1, hasraw=4, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-impl-parts-crosscrate.rs`; `//@ ignore-cross-compile`; `//@ hasraw trait.impl/rustdoc_impl_parts_crosscrate/trait.AnAutoTrait.js Bar`; `//@ hasraw - Send`; `//@ hasraw - !AnAutoTrait`; `//@ hasraw - Copy`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:rustdoc-impl-parts-crosscrate.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_impl_parts_crosscrate`
- unstable feature gate `negative_impls`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `aux-build:rustdoc-impl-parts-crosscrate.rs` 1, `hasraw` 4, `ignore-cross-compile` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
