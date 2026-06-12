# Research: sources/rust/tests/rustdoc-html/force-target-feature.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/force-target-feature.rs` is a small Rust crate or auxiliary crate named by `force-target-feature` with 12 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: (written on a spider's web) Some Struct / panic!("oh no");.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(cfg(target_feature = "avx"))]`.
Public surface under test: `struct SomeStruct`.
Rustdoc-test directives: compile-flags:--test=1, only-x86_64=1, should-fail=1.
Representative checks: `//@ only-x86_64`; `//@ compile-flags:--test -C target-feature=+avx`; `//@ should-fail`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ compile-flags:--test -C target-feature=+avx`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `compile-flags:--test` 1, `only-x86_64` 1, `should-fail` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
