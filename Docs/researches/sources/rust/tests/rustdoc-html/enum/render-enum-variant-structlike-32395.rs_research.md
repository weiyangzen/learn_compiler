# Research: sources/rust/tests/rustdoc-html/enum/render-enum-variant-structlike-32395.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/render-enum-variant-structlike-32395.rs` is a small Rust crate or auxiliary crate named by `render-enum-variant-structlike-32395` with 19 source lines and 11 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/32395.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_32395"]`.
Public surface under test: `re-export variant_struct::Foo`.
Rustdoc-test directives: !hasraw=6, aux-build:variant-struct.rs=1, build-aux-docs=1, has=2, ignore-cross-compile=1.
Representative checks: `//@ aux-build:variant-struct.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has variant_struct/enum.Foo.html`; `//@ !hasraw - 'pub qux'`; `//@ !hasraw - 'pub(crate) qux'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:variant-struct.rs`
- `//@ ignore-cross-compile`
- `extern crate variant_struct`

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `!hasraw` 6, `aux-build:variant-struct.rs` 1, `build-aux-docs` 1, `has` 2, `ignore-cross-compile` 1.
Observed generated pages include: `variant_struct/enum.Foo.html`, `issue_32395/enum.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
