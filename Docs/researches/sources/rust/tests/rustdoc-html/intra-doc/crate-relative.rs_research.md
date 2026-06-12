# Research: sources/rust/tests/rustdoc-html/intra-doc/crate-relative.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/crate-relative.rs` is a small Rust crate or auxiliary crate named by `crate-relative` with 14 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: [`crate::Test::do_test`].

## Important APIs/Data Structures

Public surface under test: `function do_test`, `struct Test`, `module demo`.
Implementation blocks under test: `impl Test<'a>`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has crate_relative/demo/index.html`; `//@ has - '//a/@href' '../struct.Test.html#method.do_test'`.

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

Directive mix: `has` 2.
Observed generated pages include: `crate_relative/demo/index.html`, `../struct.Test.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
