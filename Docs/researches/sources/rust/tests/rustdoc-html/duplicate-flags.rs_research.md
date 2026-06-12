# Research: sources/rust/tests/rustdoc-html/duplicate-flags.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/duplicate-flags.rs` is a small Rust crate or auxiliary crate named by `duplicate-flags` with 5 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: compile-flags:=1, has=1.
Representative checks: `//@ compile-flags: --document-private-items --document-private-items`; `//@ has duplicate_flags/struct.Private.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ compile-flags: --document-private-items --document-private-items`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `has` 1.
Observed generated pages include: `duplicate_flags/struct.Private.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
