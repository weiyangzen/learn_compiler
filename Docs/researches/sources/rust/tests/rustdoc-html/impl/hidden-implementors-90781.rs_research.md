# Research: sources/rust/tests/rustdoc-html/impl/hidden-implementors-90781.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/hidden-implementors-90781.rs` is a small Rust crate or auxiliary crate named by `hidden-implementors-90781` with 79 source lines and 41 rustdoc test directives.

Source comments/doc comments identify the local concern as: regression test for https://github.com/rust-lang/rust/issues/90781.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`, `#[doc(hidden)]`, `#[doc(hidden)]`, `#[doc(hidden)]`.
Public surface under test: `struct VisPub`, `struct HidPub`, `trait TPubVis`, `trait TPubHidden`, `macro implement`.
Implementation blocks under test: `impl $trait for $struct`.
Rustdoc-test directives: compile-flags:=1, has=40.
Representative checks: `//@ compile-flags: -Z unstable-options --document-hidden-items --document-private-items`; `//@ has foo/trait.TPubVis.html`; `//@ has - '//*[@id="implementors-list"]' 'HidPriv'`; `//@ has - '//*[@id="implementors-list"]' 'HidPub'`; `//@ has - '//*[@id="implementors-list"]' 'VisPriv'`; `//@ has - '//*[@id="implementors-list"]' 'VisPub'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ compile-flags: -Z unstable-options --document-hidden-items --document-private-items`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `has` 40.
Observed generated pages include: `foo/trait.TPubVis.html`, `foo/trait.TPubHidden.html`, `foo/trait.TPrivVis.html`, `foo/trait.TPrivHidden.html`, `foo/struct.VisPub.html`, `foo/struct.VisPriv.html`, `foo/struct.HidPub.html`, `foo/struct.HidPriv.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
