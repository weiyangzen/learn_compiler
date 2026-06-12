# Research: sources/rust/tests/rustdoc-html/internal.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/internal.rs` is a small Rust crate or auxiliary crate named by `internal` with 19 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: Check that the unstable marker is not added for "rustc_private". / '//*[@class="desc docblock-short"]/span[@class="stab unstable"]' \ / '//*[@class="desc docblock-short"]/span[@class="stab internal"]' \.

## Important APIs/Data Structures

Public surface under test: `struct S`.
Rustdoc-test directives: !has=2, !matches=2, compile-flags:=1, matches=1.
Representative checks: `//@ compile-flags: -Z force-unstable-if-unmarked`; `//@ !matches internal/index.html \`; `//@ !matches internal/index.html \`; `//@ matches - '//dd' 'Docs'`; `//@ !has internal/struct.S.html '//*[@class="stab unstable"]' ''`; `//@ !has internal/struct.S.html '//*[@class="stab internal"]' ''`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

A `main` function is present for executable/doctest scenarios, but in rustdoc-html mode the key observable is still the produced documentation or doctest harness behavior.

## Dependencies

- `//@ compile-flags: -Z force-unstable-if-unmarked`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 2, `!matches` 2, `compile-flags:` 1, `matches` 1.
Observed generated pages include: `internal/index.html`, `internal/struct.S.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
