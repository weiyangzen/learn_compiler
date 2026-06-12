# Research: sources/rust/tests/rustdoc-html/ensure-src-link.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/ensure-src-link.rs` is a small Rust crate or auxiliary crate named by `ensure-src-link` with 7 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that the [src] link is present on traits items..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `re-export std::iter::Iterator`.
Rustdoc-test directives: has=1.
Representative checks: `//@ has foo/trait.Iterator.html '//*[@id="method.zip"]//a[@class="src"]' "Source"`.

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

Directive mix: `has` 1.
Observed generated pages include: `foo/trait.Iterator.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
