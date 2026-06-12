# Research: sources/rust/tests/rustdoc-html/fn-pointer-arg-name.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/fn-pointer-arg-name.rs` is a small Rust crate or auxiliary crate named by `fn-pointer-arg-name` with 14 source lines and 6 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function f`, `function g`, `function mixed`.
Rustdoc-test directives: has=6.
Representative checks: `//@ has foo/fn.f.html`; `//@ has - '//pre[@class="rust item-decl"]' 'pub fn f(callback: fn(len: usize, foo: u32))'`; `//@ has foo/fn.g.html`; `//@ has - '//pre[@class="rust item-decl"]' 'pub fn g(_: fn(usize, u32))'`; `//@ has foo/fn.mixed.html`; `//@ has - '//pre[@class="rust item-decl"]' 'pub fn mixed(_: fn(_: usize, foo: u32))'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 6.
Observed generated pages include: `foo/fn.f.html`, `foo/fn.g.html`, `foo/fn.mixed.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
