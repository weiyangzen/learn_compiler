# Research: sources/rust/tests/rustdoc-html/inline_local/fully-stable-path-is-better.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/fully-stable-path-is-better.rs` is a small Rust crate or auxiliary crate named by `fully-stable-path-is-better` with 41 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: Test case for [134702] / [134702]: https://github.com/rust-lang/rust/issues/134702 / [Inside1] [Inside2].

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![stable(since = "1.0", feature = "v1")]`, `#![feature(staged_api, rustc_attrs)]`, `#[stable(since = "1.0", feature = "stb1")]`, `#[doc(inline)]`, `#[stable(since = "1.0", feature = "stb1")]`, `#[unstable(feature = "uns", issue = "135003")]`, `#[stable(since = "1.0", feature = "stb1")]`, `#[rustc_allowed_through_unstable_modules = "use stable path instead"]`, `#[stable(since = "1.0", feature = "stb2")]`, ... .
Public surface under test: `struct Inside1`, `struct Inside2`, `module stb1`, `module uns`, `module stb2`, `module nested`, `re-export crate::uns::Inside1`, `re-export crate::uns::Inside2`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has foo/nested/index.html '//a[@href="../stb1/struct.Inside1.html"]' 'Inside1'`; `//@ has foo/nested/index.html '//a[@href="../stb2/struct.Inside2.html"]' 'Inside2'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `use crate::stb1::Inside1`
- `use crate::stb2::Inside2`
- unstable feature gate `staged_api, rustc_attrs`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `has` 2.
Observed generated pages include: `foo/nested/index.html`, `../stb1/struct.Inside1.html`, `../stb2/struct.Inside2.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
