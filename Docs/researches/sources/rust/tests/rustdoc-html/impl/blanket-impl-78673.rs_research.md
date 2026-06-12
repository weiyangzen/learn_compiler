# Research: sources/rust/tests/rustdoc-html/impl/blanket-impl-78673.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/blanket-impl-78673.rs` is a small Rust crate or auxiliary crate named by `blanket-impl-78673` with 26 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/78673 / generic structs may have _both_ specific and blanket impls that apply.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "issue_78673"]`.
Public surface under test: `struct MyStruct`, `struct AnotherStruct`, `trait Something`, `trait AnAmazingTrait`.
Implementation blocks under test: `impl AnAmazingTrait for T`, `impl AnAmazingTrait for MyStruct`, `impl Something for AnotherStruct<T>`, `impl AnAmazingTrait for AnotherStruct<()>`.
Rustdoc-test directives: !has=1, has=5.
Representative checks: `//@ has 'issue_78673/struct.MyStruct.html'`; `//@ has - '//*[@class="impl"]' 'AnAmazingTrait for MyStruct'`; `//@ !has - '//*[@class="impl"]' 'AnAmazingTrait for T'`; `//@ has 'issue_78673/struct.AnotherStruct.html'`; `//@ has - '//*[@class="impl"]' 'AnAmazingTrait for AnotherStruct<()>'`; `//@ has - '//*[@class="impl"]' 'AnAmazingTrait for T'`.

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

Directive mix: `!has` 1, `has` 5.
Observed generated pages include: `issue_78673/struct.MyStruct.html`, `issue_78673/struct.AnotherStruct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
