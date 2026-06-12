# Research: sources/rust/tests/rustdoc-html/extern/extern-html-root-url.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-html-root-url.rs` is a small Rust crate or auxiliary crate named by `extern-html-root-url` with 19 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: NOTE: intentionally does not build any auxiliary docs / `html_root_url` should override `--extern-html-root-url` / `--extern-html-root-url` should apply if no `html_root_url` is given.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(no_inline)]`, `#[doc(no_inline)]`.
Public surface under test: `re-export html_root::foo`, `re-export no_html_root::bar`.
Rustdoc-test directives: aux-build:html_root.rs=1, aux-build:no_html_root.rs=1, compile-flags:-Z=1, has=3.
Representative checks: `//@ compile-flags:-Z unstable-options --extern-html-root-url html_root=https://example.com/override --extern-html-root-url no_html_root=https://example.com/override`; `//@ aux-build:html_root.rs`; `//@ aux-build:no_html_root.rs`; `//@ has extern_html_root_url/index.html`; `//@ has - '//a/@href' 'https://example.com/html_root/html_root/fn.foo.html'`; `//@ has - '//a/@href' 'https://example.com/override/no_html_root/fn.bar.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags:-Z unstable-options --extern-html-root-url html_root=https://example.com/override --extern-html-root-url no_html_root=https://example.com/override`
- `//@ aux-build:html_root.rs`
- `//@ aux-build:no_html_root.rs`
- `extern crate html_root`
- `extern crate no_html_root`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:html_root.rs` 1, `aux-build:no_html_root.rs` 1, `compile-flags:-Z` 1, `has` 3.
Observed generated pages include: `extern_html_root_url/index.html`, `//example.com/html_root/html_root/fn.foo.html`, `//example.com/override/no_html_root/fn.bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
