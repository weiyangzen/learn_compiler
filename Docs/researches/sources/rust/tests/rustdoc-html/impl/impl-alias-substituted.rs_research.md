# Research: sources/rust/tests/rustdoc-html/impl/impl-alias-substituted.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/impl-alias-substituted.rs` is a small Rust crate or auxiliary crate named by `impl-alias-substituted` with 10 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: "impl<T: Copy> Matrix<T, 3, 1>".

## Important APIs/Data Structures

Public surface under test: `function test`, `struct Matrix`, `type alias Vector`.
Implementation blocks under test: `impl Vector<T, 3>`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has "impl_alias_substituted/struct.Matrix.html" '//*[@class="impl"]//h3[@class="code-header"]' \`.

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

Directive mix: `has` 1.
Observed generated pages include: `impl_alias_substituted/struct.Matrix.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
