# Research: sources/rust/tests/rustdoc-html/inline_cross/renamed-via-module.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/renamed-via-module.rs` is a small Rust crate or auxiliary crate named by `renamed-via-module` with 29 source lines and 21 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "bar"]`.
Public surface under test: `re-export foo::iter`.
Rustdoc-test directives: aux-build:renamed-via-module.rs=1, build-aux-docs=1, has=14, ignore-cross-compile=1, matches=4.
Representative checks: `//@ aux-build:renamed-via-module.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has foo/iter/index.html`; `//@ has - '//a/[@href="struct.DeprecatedStepBy.html"]' "DeprecatedStepBy"`; `//@ has - '//a/[@href="struct.StepBy.html"]' "StepBy"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:renamed-via-module.rs`
- `//@ ignore-cross-compile`
- `extern crate foo`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:renamed-via-module.rs` 1, `build-aux-docs` 1, `has` 14, `ignore-cross-compile` 1, `matches` 4.
Observed generated pages include: `foo/iter/index.html`, `struct.DeprecatedStepBy.html`, `struct.StepBy.html`, `foo/iter/struct.DeprecatedStepBy.html`, `foo/iter/struct.StepBy.html`, `bar/iter/index.html`, `bar/iter/struct.DeprecatedStepBy.html`, `bar/iter/struct.StepBy.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
