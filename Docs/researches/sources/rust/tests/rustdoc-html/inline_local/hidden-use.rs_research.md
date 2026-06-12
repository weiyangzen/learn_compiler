# Research: sources/rust/tests/rustdoc-html/inline_local/hidden-use.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/hidden-use.rs` is a small Rust crate or auxiliary crate named by `hidden-use` with 11 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(hidden)]`.
Public surface under test: `struct Foo`, `re-export private::Foo`.
Rustdoc-test directives: !has=1, !hasraw=2, has=1.
Representative checks: `//@ has hidden_use/index.html`; `//@ !hasraw - 'private'`; `//@ !hasraw - 'Foo'`; `//@ !has hidden_use/struct.Foo.html`.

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

Directive mix: `!has` 1, `!hasraw` 2, `has` 1.
Observed generated pages include: `hidden_use/index.html`, `hidden_use/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
