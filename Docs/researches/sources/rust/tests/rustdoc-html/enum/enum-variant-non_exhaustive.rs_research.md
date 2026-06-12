# Research: sources/rust/tests/rustdoc-html/enum/enum-variant-non_exhaustive.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/enum-variant-non_exhaustive.rs` is a small Rust crate or auxiliary crate named by `enum-variant-non-exhaustive` with 18 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: regression test for https://github.com/rust-lang/rust/issues/142599 / attribute that should not be shown / we would love to use the `following-sibling::` axis / (along with an `h2[@id="aliased-type"]` query), / but unfortunately python doesn't implement that..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[non_exhaustive]`, `#[warn(unsafe_code)]`.
Public surface under test: `enum Type`, `type alias TypeAlias`.
Rustdoc-test directives: snapshot=2.
Representative checks: `//@ snapshot type-code 'foo/enum.Type.html' '//pre[@class="rust item-decl"]/code'`; `//@ snapshot type-alias-code 'foo/type.TypeAlias.html' '//pre[@class="rust item-decl"][2]/code'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `snapshot` 2.
Observed generated pages include: `foo/enum.Type.html`, `foo/type.TypeAlias.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
