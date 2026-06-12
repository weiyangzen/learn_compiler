# Research: sources/rust/tests/rustdoc-html/impl/return-impl-trait.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/return-impl-trait.rs` is a small Rust crate or auxiliary crate named by `return-impl-trait` with 16 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: Documentation.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(type_alias_impl_trait)]`.
Public surface under test: `function make_module`, `struct Module`, `trait Backend`, `type alias BackendImpl`.
Implementation blocks under test: `impl Backend for ()`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has return_impl_trait/fn.make_module.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `type_alias_impl_trait`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 1.
Observed generated pages include: `return_impl_trait/fn.make_module.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
