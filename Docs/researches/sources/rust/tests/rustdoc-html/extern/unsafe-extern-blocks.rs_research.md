# Research: sources/rust/tests/rustdoc-html/extern/unsafe-extern-blocks.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/unsafe-extern-blocks.rs` is a small Rust crate or auxiliary crate named by `unsafe-extern-blocks` with 30 source lines and 13 rustdoc test directives.

Source comments/doc comments identify the local concern as: Test to ensure the feature is working as expected. / First we check that both the static and the function have a "sup" element / to tell they're unsafe..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function bar`, `extern function foo`, `extern function bar`, `static FOO`, `static BAR`.
Rustdoc-test directives: count=2, has=11.
Representative checks: `//@ has 'foo/index.html'`; `//@ count - '//dl[@class="item-table"]//sup[@title="unsafe static"]' 1`; `//@ has - '//dl[@class="item-table"]//sup[@title="unsafe static"]' '⚠'`; `//@ count - '//dl[@class="item-table"]//sup[@title="unsafe function"]' 1`; `//@ has - '//dl[@class="item-table"]//sup[@title="unsafe function"]' '⚠'`; `//@ has 'foo/static.FOO.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `count` 2, `has` 11.
Observed generated pages include: `foo/index.html`, `foo/static.FOO.html`, `foo/static.BAR.html`, `foo/fn.foo.html`, `foo/fn.bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
