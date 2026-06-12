# Research: sources/rust/tests/rustdoc-html/enum/strip-enum-variant.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/strip-enum-variant.rs` is a small Rust crate or auxiliary crate named by `strip-enum-variant` with 12 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: Also check that `NotShown` isn't displayed in the sidebar..

## Important APIs/Data Structures

Crate/item attributes: `#[doc(hidden)]`.
Public surface under test: `enum MyThing`.
Rustdoc-test directives: !has=1, has=3, snapshot=1.
Representative checks: `//@ has strip_enum_variant/enum.MyThing.html`; `//@ has - '//code' 'Shown'`; `//@ !has - '//code' 'NotShown'`; `//@ has - '//code' '// some variants omitted'`; `//@ snapshot no-not-shown - '//*[@class="sidebar-elems"]/section/*[@class="block variant"]'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `!has` 1, `has` 3, `snapshot` 1.
Observed generated pages include: `strip_enum_variant/enum.MyThing.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
