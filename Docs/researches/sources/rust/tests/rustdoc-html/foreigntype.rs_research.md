# Research: sources/rust/tests/rustdoc-html/foreigntype.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/foreigntype.rs` is a small Rust crate or auxiliary crate named by `foreigntype` with 19 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(extern_types)]`.
Public surface under test: `function do_something`, `trait Trait`, `type alias ExtType`.
Implementation blocks under test: `impl ExtType`, `impl Trait for ExtType`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has foreigntype/foreigntype.ExtType.html`; `//@ has - '//a[@class="fn"]' 'do_something'`; `//@ has foreigntype/trait.Trait.html '//a[@class="foreigntype"]' 'ExtType'`; `//@ has foreigntype/index.html '//a[@class="foreigntype"]' 'ExtType'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `extern_types`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `foreigntype/foreigntype.ExtType.html`, `foreigntype/trait.Trait.html`, `foreigntype/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
