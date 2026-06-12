# Research: sources/rust/tests/rustdoc-html/inline_local/macro_by_example.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/macro_by_example.rs` is a small Rust crate or auxiliary crate named by `macro-by-example` with 18 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: docs for foo.

## Important APIs/Data Structures

Crate/item attributes: `#[deprecated(since = "1.2.3", note = "text")]`, `#[macro_export]`, `#[doc(inline)]`.
Public surface under test: `module macros`, `re-export foo as bar`, `macro foo`.
Rustdoc-test directives: !hasraw=1, has=5.
Representative checks: `//@ has macro_by_example/macros/index.html`; `//@ !hasraw - 'pub use foo as bar;'`; `//@ has macro_by_example/macros/macro.bar.html`; `//@ has - '//*[@class="docblock"]' 'docs for foo'`; `//@ has - '//*[@class="stab deprecated"]' 'Deprecated since 1.2.3: text'`; `//@ has - '//a/@href' 'macro_by_example.rs.html#4-6'`.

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

Directive mix: `!hasraw` 1, `has` 5.
Observed generated pages include: `macro_by_example/macros/index.html`, `macro_by_example/macros/macro.bar.html`, `macro_by_example.rs.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
