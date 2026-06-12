# Research: sources/rust/tests/rustdoc-html/extern/extern-default-method.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-default-method.rs` is a small Rust crate or auxiliary crate named by `extern-default-method` with 24 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: ignore-tidy-linelength / For this test, the dependency is compiled but not documented. / Still, the struct from the external crate and its impl should be documented since / the struct is re-exported from this crate. / However, the method in the trait impl should *not* have a link (an `href` attribute) to.

## Important APIs/Data Structures

Public surface under test: `re-export ext::Struct`.
Rustdoc-test directives: aux-build:rustdoc-extern-default-method.rs=1, count=2, has=1, ignore-cross-compile=1, snapshot=1.
Representative checks: `//@ aux-build:rustdoc-extern-default-method.rs`; `//@ ignore-cross-compile`; `//@ count extern_default_method/struct.Struct.html '//*[@id="method.provided"]' 1`; `//@ count extern_default_method/struct.Struct.html '//*[@id="method.provided"]//a[@class="fn"]' 1`; `//@ snapshot no_href_on_anchor - '//*[@id="method.provided"]//a[@class="fn"]'`; `//@ has extern_default_method/struct.Struct.html '//*[@id="method.provided"]//a[@class="anchor"]/@href' #method.provided`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:rustdoc-extern-default-method.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_extern_default_method`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:rustdoc-extern-default-method.rs` 1, `count` 2, `has` 1, `ignore-cross-compile` 1, `snapshot` 1.
Observed generated pages include: `extern_default_method/struct.Struct.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
