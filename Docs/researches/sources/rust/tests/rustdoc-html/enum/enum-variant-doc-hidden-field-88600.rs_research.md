# Research: sources/rust/tests/rustdoc-html/enum/enum-variant-doc-hidden-field-88600.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/enum-variant-doc-hidden-field-88600.rs` is a small Rust crate or auxiliary crate named by `enum-variant-doc-hidden-field-88600` with 38 source lines and 15 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensure that #[doc(hidden)] is applied correctly in enum variant fields. / https://github.com/rust-lang/rust/issues/88600 / Denotes a field which should be hidden. / Denotes a field which should not be hidden (shown)..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`.
Public surface under test: `struct H`, `struct S`, `enum FooEnum`.
Rustdoc-test directives: count=6, has=9.
Representative checks: `//@ has foo/enum.FooEnum.html`; `//@ has - '//*[@id="variant.HiddenTupleItem"]//h3' 'HiddenTupleItem(/* private fields */)'`; `//@ count - '//*[@id="variant.HiddenTupleItem.field.0"]' 0`; `//@ has - '//*[@id="variant.MultipleHidden"]//h3' 'MultipleHidden(/* private fields */)'`; `//@ count - '//*[@id="variant.MultipleHidden.field.0"]' 0`; `//@ count - '//*[@id="variant.MultipleHidden.field.1"]' 0`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `count` 6, `has` 9.
Observed generated pages include: `foo/enum.FooEnum.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
