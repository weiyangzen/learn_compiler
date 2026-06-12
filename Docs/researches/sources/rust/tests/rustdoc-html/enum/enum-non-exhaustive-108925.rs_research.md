# Research: sources/rust/tests/rustdoc-html/enum/enum-non-exhaustive-108925.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/enum-non-exhaustive-108925.rs` is a small Rust crate or auxiliary crate named by `enum-non-exhaustive-108925` with 14 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/108925.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foo"]`, `#[non_exhaustive]`, `#[doc(hidden)]`.
Public surface under test: `enum MyThing`.
Rustdoc-test directives: !has=2, has=2.
Representative checks: `//@ has foo/enum.MyThing.html`; `//@ has - '//code' 'Shown'`; `//@ !has - '//code' 'NotShown'`; `//@ !has - '//code' '// some variants omitted'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `!has` 2, `has` 2.
Observed generated pages include: `foo/enum.MyThing.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
