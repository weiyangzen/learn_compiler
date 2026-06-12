# Research: sources/rust/tests/rustdoc-html/inline_local/please_inline.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/please_inline.rs` is a small Rust crate or auxiliary crate named by `please-inline` with 20 source lines and 6 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(inline)]`, `#[feature(inline)]`.
Public surface under test: `struct Foo`, `module foo`, `module a`, `module b`, `re-export foo::' //@ has please_inline/a/struct.Foo.html #[doc(inline)] pub use foo::Foo`, `re-export foo::' //@ !has please_inline/b/struct.Foo.html #[feature(inline)] pub use foo::Foo`.
Rustdoc-test directives: !has=1, !hasraw=1, has=3, hasraw=1.
Representative checks: `//@ has please_inline/a/index.html`; `//@ !hasraw - 'pub use foo::'`; `//@ has please_inline/a/struct.Foo.html`; `//@ has please_inline/b/index.html`; `//@ hasraw - 'pub use foo::'`; `//@ !has please_inline/b/struct.Foo.html`.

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

Directive mix: `!has` 1, `!hasraw` 1, `has` 3, `hasraw` 1.
Observed generated pages include: `please_inline/a/index.html`, `please_inline/a/struct.Foo.html`, `please_inline/b/index.html`, `please_inline/b/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
