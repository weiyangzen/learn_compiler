# Research: sources/rust/tests/rustdoc-html/intra-doc/anchors.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/anchors.rs` is a small Rust crate or auxiliary crate named by `anchors` with 25 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: I want... / # Anchor! / I want... / To link to [Something#Anchor!] / Primitives?.

## Important APIs/Data Structures

Public surface under test: `function x`, `struct Something`, `struct SomeOtherType`, `module usize`.
Rustdoc-test directives: has=6.
Representative checks: `//@ has anchors/struct.SomeOtherType.html`; `//@ has - '//a/@href' 'struct.Something.html#Anchor!'`; `//@ has anchors/fn.x.html`; `//@ has - '//a/@href' '{{channel}}/std/primitive.u32.html#hello'`; `//@ has anchors/usize/index.html`; `//@ has - '//a/@href' '{{channel}}/std/primitive.usize.html#x'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 6.
Observed generated pages include: `anchors/struct.SomeOtherType.html`, `struct.Something.html`, `anchors/fn.x.html`, `/std/primitive.u32.html`, `anchors/usize/index.html`, `/std/primitive.usize.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
