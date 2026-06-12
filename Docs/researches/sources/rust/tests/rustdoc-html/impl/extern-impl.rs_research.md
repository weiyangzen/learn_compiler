# Research: sources/rust/tests/rustdoc-html/impl/extern-impl.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/extern-impl.rs` is a small Rust crate or auxiliary crate named by `extern-impl` with 28 source lines and 10 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function rust0`, `function c0`, `extern function rust1`, `extern function c1`, `extern function system0`, `struct Foo`, `trait Bar`.
Implementation blocks under test: `impl Foo`, `impl Bar for fn()`, `impl Bar for extern fn()`, `impl Bar for extern "system" fn()`.
Rustdoc-test directives: has=10.
Representative checks: `//@ has foo/struct.Foo.html`; `//@ has - '//h4[@class="code-header"]' 'fn rust0()'`; `//@ has - '//h4[@class="code-header"]' 'fn rust1()'`; `//@ has - '//h4[@class="code-header"]' 'extern "C" fn c0()'`; `//@ has - '//h4[@class="code-header"]' 'extern "C" fn c1()'`; `//@ has - '//h4[@class="code-header"]' 'extern "system" fn system0()'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `has` 10.
Observed generated pages include: `foo/struct.Foo.html`, `foo/trait.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
