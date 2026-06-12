# Research: sources/rust/tests/rustdoc-html/enum/enum-variant-value.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/enum-variant-value.rs` is a small Rust crate or auxiliary crate named by `enum-variant-value` with 214 source lines and 108 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that the variant value is displayed with underscores but without / a type name at the end. / In this case, since all variants are C-like variants and at least one of them / has its value set, we display values for all of them. / In this case, all variants are C-like variants but none of them has its value set..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[repr(u32)]`, `#[repr(isize)]`, `#[repr(C)]`, `#[repr(C)]`, `#[repr(u32)]`, `#[repr(u32)]`.
Public surface under test: `enum A`, `enum B`, `enum C`, `enum D`, `enum I`, `enum J`, `enum K`, `enum L`, `enum M`, `enum R`, `enum S`, `constant X`, `re-export bar::E`, `re-export bar::F`, `re-export bar::G`, `re-export bar::H`, `re-export bar::N`, `re-export bar::O`, `re-export bar::P`, `re-export bar::Q`.
Rustdoc-test directives: aux-build:enum-variant.rs=1, has=71, matches=36.
Representative checks: `//@ aux-build:enum-variant.rs`; `//@ has 'foo/enum.A.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'A = 12,'`; `//@ has - '//*[@class="rust item-decl"]/code' 'B = 13,'`; `//@ has - '//*[@class="rust item-decl"]/code' 'C = 1_245,'`; `//@ matches - '//*[@id="variant.A"]/h3' '^A = 12$'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:enum-variant.rs`
- `extern crate bar`

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

Directive mix: `aux-build:enum-variant.rs` 1, `has` 71, `matches` 36.
Observed generated pages include: `foo/enum.A.html`, `foo/enum.B.html`, `foo/enum.C.html`, `foo/enum.D.html`, `foo/enum.E.html`, `foo/enum.F.html`, `foo/enum.G.html`, `foo/enum.H.html`, `foo/enum.I.html`, `foo/enum.J.html`, `foo/enum.K.html`, `foo/enum.L.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
