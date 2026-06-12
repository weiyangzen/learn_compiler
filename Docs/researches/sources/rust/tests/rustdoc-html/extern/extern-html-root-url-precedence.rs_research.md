# Research: sources/rust/tests/rustdoc-html/extern/extern-html-root-url-precedence.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-html-root-url-precedence.rs` is a small Rust crate or auxiliary crate named by `extern-html-root-url-precedence` with 8 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: --extern-html-root should take precedence if `--takes-precedence` is passed.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(no_inline)]`.
Public surface under test: `re-export std::iter`.
Rustdoc-test directives: compile-flags:-Z=1, has=2.
Representative checks: `//@ compile-flags:-Z unstable-options --extern-html-root-url core=https://example.com/core/0.1.0 --extern-html-root-takes-precedence`; `//@ has extern_html_root_url_precedence/index.html`; `//@ has - '//a/@href' 'https://example.com/core/0.1.0/core/iter/index.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags:-Z unstable-options --extern-html-root-url core=https://example.com/core/0.1.0 --extern-html-root-takes-precedence`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `compile-flags:-Z` 1, `has` 2.
Observed generated pages include: `extern_html_root_url_precedence/index.html`, `//example.com/core/0.1.0/core/iter/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
