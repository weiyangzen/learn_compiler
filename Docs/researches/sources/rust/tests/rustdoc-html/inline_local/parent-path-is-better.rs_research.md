# Research: sources/rust/tests/rustdoc-html/inline_local/parent-path-is-better.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/parent-path-is-better.rs` is a small Rust crate or auxiliary crate named by `parent-path-is-better` with 41 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: Test case for [134702] / [134702]: https://github.com/rust-lang/rust/issues/134702 / [Inside1] [Inside2] / [Inside1::stuff] [Inside2::stuff].

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(inline)]`, `#[doc(inline)]`.
Public surface under test: `function stuff`, `struct Inside1`, `struct Inside2`, `module inside1`, `module inside2`, `module nested`, `re-export self::inner::Inside1`, `re-export self::inner::Inside2`, `re-export inside1::Inside1`, `re-export inside2::Inside2`.
Implementation blocks under test: `impl Inside1`, `impl Inside2`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has foo/nested/index.html '//a[@href="../struct.Inside1.html"]' 'Inside1'`; `//@ has foo/nested/index.html '//a[@href="../struct.Inside2.html"]' 'Inside2'`; `//@ has foo/nested/index.html '//a[@href="../struct.Inside1.html#method.stuff"]' 'Inside1::stuff'`; `//@ has foo/nested/index.html '//a[@href="../struct.Inside2.html#method.stuff"]' 'Inside2::stuff'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use crate::inside1::Inside1`
- `use crate::inside2::Inside2`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `foo/nested/index.html`, `../struct.Inside1.html`, `../struct.Inside2.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
