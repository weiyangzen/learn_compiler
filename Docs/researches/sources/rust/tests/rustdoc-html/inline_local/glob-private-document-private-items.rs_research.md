# Research: sources/rust/tests/rustdoc-html/inline_local/glob-private-document-private-items.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/glob-private-document-private-items.rs` is a small Rust crate or auxiliary crate named by `glob-private-document-private-items` with 49 source lines and 30 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Mod2Public`, `struct Mod1Public`, `re-export self::mod2::*`, `re-export mod1::*`.
Rustdoc-test directives: !has=7, !hasraw=5, compile-flags:=1, has=9, hasraw=8.
Representative checks: `//@ compile-flags: --document-private-items`; `//@ has foo/index.html`; `//@ hasraw - "mod1"`; `//@ hasraw - "Mod1Public"`; `//@ !hasraw - "Mod1Private"`; `//@ !hasraw - "mod2"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags: --document-private-items`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `!has` 7, `!hasraw` 5, `compile-flags:` 1, `has` 9, `hasraw` 8.
Observed generated pages include: `foo/index.html`, `foo/struct.Mod1Public.html`, `foo/struct.Mod1Private.html`, `foo/struct.Mod2Public.html`, `foo/struct.Mod2Private.html`, `foo/mod1/index.html`, `foo/mod1/struct.Mod1Public.html`, `foo/mod1/struct.Mod1Private.html`, `foo/mod1/struct.Mod2Public.html`, `foo/mod1/struct.Mod2Private.html`, `foo/mod1/mod2/index.html`, `foo/mod1/mod2/struct.Mod2Public.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
