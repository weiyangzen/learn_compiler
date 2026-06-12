# Research: sources/rust/tests/rustdoc-html/extern/link-extern-crate-33178.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/link-extern-crate-33178.rs` is a small Rust crate or auxiliary crate named by `link-extern-crate-33178` with 18 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/33178.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_33178"]`.
Public surface under test: `extern crate empty`, `extern crate variant_struct`, `extern crate self`.
Rustdoc-test directives: aux-build:empty.rs=1, aux-build:variant-struct.rs=1, build-aux-docs=1, has=4, ignore-cross-compile=1.
Representative checks: `//@ aux-build:empty.rs`; `//@ aux-build:variant-struct.rs`; `//@ build-aux-docs`; `//@ ignore-cross-compile`; `//@ has issue_33178/index.html`; `//@ has - '//a[@title="mod empty"][@href="../empty/index.html"]' empty`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:empty.rs`
- `//@ aux-build:variant-struct.rs`
- `//@ ignore-cross-compile`
- `extern crate empty`
- `extern crate variant_struct`
- `extern crate self`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:empty.rs` 1, `aux-build:variant-struct.rs` 1, `build-aux-docs` 1, `has` 4, `ignore-cross-compile` 1.
Observed generated pages include: `issue_33178/index.html`, `../empty/index.html`, `../variant_struct/index.html`, `index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
