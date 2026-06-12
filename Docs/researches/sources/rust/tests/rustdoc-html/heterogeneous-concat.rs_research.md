# Research: sources/rust/tests/rustdoc-html/heterogeneous-concat.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/heterogeneous-concat.rs` is a small Rust crate or auxiliary crate named by `heterogeneous-concat` with 12 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: regression test for https://github.com/rust-lang/rust/issues/85763 / be concatenated..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc = " Some text"]`, `#[doc = r" that should"]`.
Public surface under test: `function main`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has foo/index.html '//main' 'Some text that should be concatenated.'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

A `main` function is present for executable/doctest scenarios, but in rustdoc-html mode the key observable is still the produced documentation or doctest harness behavior.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 1.
Observed generated pages include: `foo/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
