# Research: sources/rust/tests/rustdoc-html/inline_local/pub-re-export-28537.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/pub-re-export-28537.rs` is a small Rust crate or auxiliary crate named by `pub-re-export-28537` with 21 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/28537.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="foo"]`, `#[doc(hidden)]`.
Public surface under test: `struct Foo`, `struct Bar`, `module foo`, `re-export self::bar::Bar`, `re-export foo::Foo`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has foo/struct.Foo.html`; `//@ has foo/struct.Bar.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `has` 2.
Observed generated pages include: `foo/struct.Foo.html`, `foo/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
