# Research: sources/rust/tests/rustdoc-html/document-hidden-items-15347.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/document-hidden-items-15347.rs` is a small Rust crate or auxiliary crate named by `document-hidden-items-15347` with 9 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/15347.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_15347"]`, `#[doc(hidden)]`.
Public surface under test: `function foo`.
Rustdoc-test directives: compile-flags:=1, has=1.
Representative checks: `//@ compile-flags: -Z unstable-options --document-hidden-items`; `//@ has issue_15347/fn.foo.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ compile-flags: -Z unstable-options --document-hidden-items`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `has` 1.
Observed generated pages include: `issue_15347/fn.foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
