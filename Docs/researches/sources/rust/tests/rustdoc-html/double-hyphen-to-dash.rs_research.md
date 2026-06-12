# Research: sources/rust/tests/rustdoc-html/double-hyphen-to-dash.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/double-hyphen-to-dash.rs` is a small Rust crate or auxiliary crate named by `double-hyphen-to-dash` with 10 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that `--` (double-hyphen) is correctly converted into `–` (dash)..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Bar`.
Rustdoc-test directives: has=2.
Representative checks: `//@ has 'foo/index.html' '//dd' '–'`; `//@ has 'foo/struct.Bar.html' '//*[@class="docblock"]' '–'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 2.
Observed generated pages include: `foo/index.html`, `foo/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
