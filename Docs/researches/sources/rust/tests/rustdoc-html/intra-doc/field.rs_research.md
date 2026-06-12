# Research: sources/rust/tests/rustdoc-html/intra-doc/field.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/field.rs` is a small Rust crate or auxiliary crate named by `field` with 25 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: [start][std::ops::Range::start] / [not_found][core::io::ErrorKind::NotFound] / `x`[field@crate::FieldAndMethod::x] / [X][variant@crate::VariantAndMethod::X].

## Important APIs/Data Structures

Public surface under test: `function x`, `struct FieldAndMethod`, `enum VariantAndMethod`.
Implementation blocks under test: `impl FieldAndMethod`, `impl VariantAndMethod`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has field/index.html '//a[@href="{{channel}}/core/ops/range/struct.Range.html#structfield.start"]' 'start'`; `//@ has field/index.html '//a[@href="{{channel}}/core/io/error/enum.ErrorKind.html#variant.NotFound"]' 'not_found'`; `//@ has field/index.html '//a[@href="struct.FieldAndMethod.html#structfield.x"]' 'x'`; `//@ has field/index.html '//a[@href="enum.VariantAndMethod.html#variant.X"]' 'X'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `field/index.html`, `/core/ops/range/struct.Range.html`, `/core/io/error/enum.ErrorKind.html`, `struct.FieldAndMethod.html`, `enum.VariantAndMethod.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
