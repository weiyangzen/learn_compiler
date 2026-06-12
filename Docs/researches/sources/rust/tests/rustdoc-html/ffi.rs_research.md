# Research: sources/rust/tests/rustdoc-html/ffi.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/ffi.rs` is a small Rust crate or auxiliary crate named by `ffi` with 17 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: 'pub unsafe extern "C" fn params_are_unnamed(_: i32, _: u32)'.

## Important APIs/Data Structures

Public surface under test: `function another`, `function params_are_unnamed`, `extern function foreigner`, `extern function another`, `extern function params_are_unnamed`, `re-export lib::foreigner`.
Rustdoc-test directives: aux-build:rustdoc-ffi.rs=1, has=3, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-ffi.rs`; `//@ ignore-cross-compile`; `//@ has ffi/fn.foreigner.html //pre 'pub unsafe extern "C" fn foreigner(cold_as_ice: u32)'`; `//@ has ffi/fn.another.html //pre 'pub unsafe extern "C" fn another(cold_as_ice: u32)'`; `//@ has ffi/fn.params_are_unnamed.html //pre \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:rustdoc-ffi.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_ffi`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `aux-build:rustdoc-ffi.rs` 1, `has` 3, `ignore-cross-compile` 1.
Observed generated pages include: `ffi/fn.foreigner.html`, `ffi/fn.another.html`, `ffi/fn.params_are_unnamed.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
