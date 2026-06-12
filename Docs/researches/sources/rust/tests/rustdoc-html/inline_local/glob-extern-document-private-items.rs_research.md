# Research: sources/rust/tests/rustdoc-html/inline_local/glob-extern-document-private-items.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/glob-extern-document-private-items.rs` is a small Rust crate or auxiliary crate named by `glob-extern-document-private-items` with 26 source lines and 12 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function public_fn`, `re-export mod1::*`.
Rustdoc-test directives: !has=1, !hasraw=1, compile-flags:=1, has=5, hasraw=4.
Representative checks: `//@ compile-flags: --document-private-items`; `//@ has foo/index.html`; `//@ hasraw - "mod1"`; `//@ hasraw - "public_fn"`; `//@ !hasraw - "private_fn"`; `//@ has foo/fn.public_fn.html`.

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

Directive mix: `!has` 1, `!hasraw` 1, `compile-flags:` 1, `has` 5, `hasraw` 4.
Observed generated pages include: `foo/index.html`, `foo/fn.public_fn.html`, `foo/fn.private_fn.html`, `foo/mod1/index.html`, `foo/mod1/fn.public_fn.html`, `foo/mod1/fn.private_fn.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
