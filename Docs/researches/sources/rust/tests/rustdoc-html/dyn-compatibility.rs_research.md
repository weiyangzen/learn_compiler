# Research: sources/rust/tests/rustdoc-html/dyn-compatibility.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/dyn-compatibility.rs` is a small Rust crate or auxiliary crate named by `dyn-compatibility` with 28 source lines and 12 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Foo`, `trait DynIncompatible`, `trait DynIncompatible2`, `trait DynCompatible`.
Rustdoc-test directives: !has=2, count=2, has=8.
Representative checks: `//@ has 'foo/trait.DynIncompatible.html'`; `//@ has - '//*[@class="dyn-compatibility-info"]' 'This trait is not dyn compatible.'`; `//@ has - '//*[@id="dyn-compatibility"]' 'Dyn Compatibility'`; `//@ has 'foo/trait.DynIncompatible2.html'`; `//@ has - '//*[@class="dyn-compatibility-info"]' 'This trait is not dyn compatible.'`; `//@ has - '//*[@id="dyn-compatibility"]' 'Dyn Compatibility'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 2, `count` 2, `has` 8.
Observed generated pages include: `foo/trait.DynIncompatible.html`, `foo/trait.DynIncompatible2.html`, `foo/trait.DynCompatible.html`, `foo/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
