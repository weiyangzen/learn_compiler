# Research: sources/rust/tests/rustdoc-html/impl/impl-on-ty-alias-issue-119015.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-on-ty-alias-issue-119015.rs` is a small Rust crate or auxiliary crate named by `impl-on-ty-alias-issue-119015` with 28 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: There should be only `type A`..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function a`, `struct S`, `type alias A`.
Implementation blocks under test: `impl Default for A`, `impl A`.
Rustdoc-test directives: count=1, has=5.
Representative checks: `//@ has 'foo/index.html'`; `//@ count - '//*[@class="item-table"]//dt' 1`; `//@ has - '//dt/a[@href="type.A.html"]' 'A'`; `//@ has 'foo/type.A.html'`; `//@ has - '//*[@id="method.default"]/h4' 'fn default() -> Self'`; `//@ has - '//*[@id="method.a"]/h4' 'pub fn a(&self)'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `use foo::S`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `count` 1, `has` 5.
Observed generated pages include: `foo/index.html`, `type.A.html`, `foo/type.A.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
