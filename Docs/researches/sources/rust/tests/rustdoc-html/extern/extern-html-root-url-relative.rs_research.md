# Research: sources/rust/tests/rustdoc-html/extern/extern-html-root-url-relative.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-html-root-url-relative.rs` is a small Rust crate or auxiliary crate named by `extern-html-root-url-relative` with 28 source lines and 10 rustdoc test directives.

Source comments/doc comments identify the local concern as: At depth 1 (top-level), the href should be ../core/... / At depth 2 (inside a module), the href should be ../../core/... / Also depth 2, but for an intra-doc link. / [write](<core::ptr::write()>) / link-to-definition.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(no_inline)]`, `#[doc(no_inline)]`.
Public surface under test: `module nested`, `module intra_doc_link`, `re-export std::iter`, `re-export std::future`.
Rustdoc-test directives: compile-flags:-Z=1, has=9.
Representative checks: `//@ compile-flags:-Z unstable-options --extern-html-root-url core=../ --extern-html-root-takes-precedence --generate-link-to-definition`; `//@ has extern_html_root_url_relative/index.html`; `//@ has - '//a/@href' '../core/iter/index.html'`; `//@ has extern_html_root_url_relative/nested/index.html`; `//@ has - '//a/@href' '../../core/future/index.html'`; `//@ has extern_html_root_url_relative/intra_doc_link/index.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags:-Z unstable-options --extern-html-root-url core=../ --extern-html-root-takes-precedence --generate-link-to-definition`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `compile-flags:-Z` 1, `has` 9.
Observed generated pages include: `extern_html_root_url_relative/index.html`, `../core/iter/index.html`, `extern_html_root_url_relative/nested/index.html`, `../../core/future/index.html`, `extern_html_root_url_relative/intra_doc_link/index.html`, `../../core/ptr/fn.write.html`, `src/extern_html_root_url_relative/extern-html-root-url-relative.rs.html`, `../../core/iter/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
