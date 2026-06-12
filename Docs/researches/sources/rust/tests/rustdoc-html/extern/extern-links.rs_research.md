# Research: sources/rust/tests/rustdoc-html/extern/extern-links.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-links.rs` is a small Rust crate or auxiliary crate named by `extern-links` with 22 source lines and 6 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(no_inline)]`, `#[doc(no_inline)]`, `#[doc(hidden)]`.
Public surface under test: `module hidden`, `re-export extern_links as extern_links2`, `re-export extern_links::Foo`, `re-export extern_links`, `extern crate extern_links`.
Rustdoc-test directives: !has=4, aux-build:extern-links.rs=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:extern-links.rs`; `//@ ignore-cross-compile`; `//@ !has foo/index.html '//a' 'extern_links'`; `//@ !has foo/index.html '//a' 'Foo'`; `//@ !has foo/hidden/extern_links/index.html`; `//@ !has foo/hidden/extern_links/struct.Foo.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:extern-links.rs`
- `//@ ignore-cross-compile`
- `extern crate extern_links`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `!has` 4, `aux-build:extern-links.rs` 1, `ignore-cross-compile` 1.
Observed generated pages include: `foo/index.html`, `foo/hidden/extern_links/index.html`, `foo/hidden/extern_links/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
