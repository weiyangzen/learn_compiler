# Research: sources/rust/tests/rustdoc-html/inline-rename-34473.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/inline-rename-34473.rs` is a small Rust crate or auxiliary crate named by `inline-rename-34473` with 14 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/34473.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct SomeTypeWithLongName`, `re-export second::{SomeTypeWithLongName as SomeType}`.
Rustdoc-test directives: !has=1, !hasraw=1, has=2.
Representative checks: `//@ has foo/index.html`; `//@ !hasraw - SomeTypeWithLongName`; `//@ has foo/struct.SomeType.html`; `//@ !has foo/struct.SomeTypeWithLongName.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 1, `!hasraw` 1, `has` 2.
Observed generated pages include: `foo/index.html`, `foo/struct.SomeType.html`, `foo/struct.SomeTypeWithLongName.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
