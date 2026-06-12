# Research: sources/rust/tests/rustdoc-html/inline_local/private-reexport-in-public-api-private-81141.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/private-reexport-in-public-api-private-81141.rs` is a small Rust crate or auxiliary crate named by `private-reexport-in-public-api-private-81141` with 34 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/81141 / It's a fully private re-export so it should not be displayed. / It's public re-export inside a private module so it should be visible. / It's a non-public, so it doesn't appear in documentation so it should not be visible..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function bar`, `function bar2`, `function bar3`, `struct Bar`, `re-export self::Bar as Inner`.
Rustdoc-test directives: compile-flags:=1, has=6.
Representative checks: `//@ compile-flags: --document-private-items`; `//@ has 'foo/fn.bar.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'pub fn bar() -> Bar'`; `//@ has 'foo/fn.bar2.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'pub fn bar2() -> Inner'`; `//@ has 'foo/fn.bar3.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags: --document-private-items`
- `use crate::bar::Bar as Alias`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `has` 6.
Observed generated pages include: `foo/fn.bar.html`, `foo/fn.bar2.html`, `foo/fn.bar3.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
