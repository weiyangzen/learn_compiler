# Research: sources/rust/tests/rustdoc-html/extern/extern-html-alias.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-html-alias.rs` is a small Rust crate or auxiliary crate named by `extern-html-alias` with 10 source lines and 5 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `re-export renamed as yet_different_name`.
Rustdoc-test directives: aux-crate:externs_name=empty.rs=1, compile-flags:-Z=1, edition:=1, has=2.
Representative checks: `//@ compile-flags:-Z unstable-options --extern-html-root-url externs_name=https://renamed.example.com --extern-html-root-url empty=https://bad.invalid`; `//@ aux-crate:externs_name=empty.rs`; `//@ edition: 2018`; `//@ has extern_html_alias/index.html`; `//@ has - '//a/@href' 'https://renamed.example.com/empty/index.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags:-Z unstable-options --extern-html-root-url externs_name=https://renamed.example.com --extern-html-root-url empty=https://bad.invalid`
- `//@ aux-crate:externs_name=empty.rs`
- `//@ edition: 2018`
- `extern crate externs_name`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-crate:externs_name=empty.rs` 1, `compile-flags:-Z` 1, `edition:` 1, `has` 2.
Observed generated pages include: `extern_html_alias/index.html`, `//renamed.example.com/empty/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
