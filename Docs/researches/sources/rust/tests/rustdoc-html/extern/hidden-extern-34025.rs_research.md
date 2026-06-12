# Research: sources/rust/tests/rustdoc-html/extern/hidden-extern-34025.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/hidden-extern-34025.rs` is a small Rust crate or auxiliary crate named by `hidden-extern-34025` with 14 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/34025.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`, `#[doc(hidden)]`.
Public surface under test: `function foo`, `module sys`.
Rustdoc-test directives: !has=3.
Representative checks: `//@ !has 'foo/sys/index.html'`; `//@ !has 'foo/sys/sidebar-items.js'`; `//@ !has 'foo/sys/fn.foo.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `!has` 3.
Observed generated pages include: `foo/sys/index.html`, `foo/sys/fn.foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
