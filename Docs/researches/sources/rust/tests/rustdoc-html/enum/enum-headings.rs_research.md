# Research: sources/rust/tests/rustdoc-html/enum/enum-headings.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/enum-headings.rs` is a small Rust crate or auxiliary crate named by `enum-headings` with 41 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: A token! / # First / Some following text... / A declaration! / # Variant-First.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[non_exhaustive]`.
Public surface under test: `enum Token`.
Rustdoc-test directives: has=7.
Representative checks: `//@ has foo/enum.Token.html`; `//@ has - '//h2[@id="first"]' "First"`; `//@ has - '//h4[@id="variant-first"]' "Variant-First"`; `//@ has - '//h5[@id="variant-field-first"]' "Variant-Field-First"`; `//@ has - '//h5[@id="variant-tuple-field-first"]' "Variant-Tuple-Field-First"`; `//@ has - '//h4[@id="non-exhaustive-first"]' "Non-Exhaustive-First"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `has` 7.
Observed generated pages include: `foo/enum.Token.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
