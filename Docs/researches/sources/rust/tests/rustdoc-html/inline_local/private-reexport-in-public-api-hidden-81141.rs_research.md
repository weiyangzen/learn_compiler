# Research: sources/rust/tests/rustdoc-html/inline_local/private-reexport-in-public-api-hidden-81141.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/private-reexport-in-public-api-hidden-81141.rs` is a small Rust crate or auxiliary crate named by `private-reexport-in-public-api-hidden-81141` with 18 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/81141.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`.
Public surface under test: `function bar`, `struct Bar`, `re-export crate::bar::Bar as Alias`.
Rustdoc-test directives: compile-flags:=1, has=2.
Representative checks: `//@ compile-flags: -Z unstable-options --document-hidden-items`; `//@ has 'foo/fn.bar.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'pub fn bar() -> Alias'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags: -Z unstable-options --document-hidden-items`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `has` 2.
Observed generated pages include: `foo/fn.bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
