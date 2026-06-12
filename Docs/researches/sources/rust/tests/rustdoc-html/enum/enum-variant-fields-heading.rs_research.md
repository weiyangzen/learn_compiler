# Research: sources/rust/tests/rustdoc-html/enum/enum-variant-fields-heading.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/enum-variant-fields-heading.rs` is a small Rust crate or auxiliary crate named by `enum-variant-fields-heading` with 19 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: This is a regression test for <https://github.com/rust-lang/rust/issues/118195>. / It ensures that the "Fields" heading is not generated if no field is displayed. / A variant with no fields / A variant with hidden fields.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `enum Foo`.
Rustdoc-test directives: count=2, has=3, snapshot=1.
Representative checks: `//@ has 'foo/enum.Foo.html'`; `//@ has - '//*[@id="variant.A"]' 'A'`; `//@ count - '//*[@id="variant.A.fields"]' 0`; `//@ has - '//*[@id="variant.B"]' 'B'`; `//@ count - '//*[@id="variant.B.fields"]' 0`; `//@ snapshot variants - '//*[@id="main-content"]/*[@class="variants"]'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `count` 2, `has` 3, `snapshot` 1.
Observed generated pages include: `foo/enum.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
