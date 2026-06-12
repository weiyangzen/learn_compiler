# Research: sources/rust/tests/rustdoc-html/extern/link-extern-crate-item-30109.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/link-extern-crate-item-30109.rs` is a small Rust crate or auxiliary crate named by `link-extern-crate-item-30109` with 18 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/30109 / '//a/@href' '../issue_30109_1/struct.Bar.html'.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_30109"]`.
Public surface under test: `trait Foo`, `module quux`.
Implementation blocks under test: `impl Foo for Bar`.
Rustdoc-test directives: aux-build:issue-30109-1.rs=1, build-aux-docs=1, has=1, ignore-cross-compile=1.
Representative checks: `//@ build-aux-docs`; `//@ aux-build:issue-30109-1.rs`; `//@ ignore-cross-compile`; `//@ has issue_30109/quux/trait.Foo.html \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:issue-30109-1.rs`
- `//@ ignore-cross-compile`
- `extern crate issue_30109_1`
- `use self::bar::Bar`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:issue-30109-1.rs` 1, `build-aux-docs` 1, `has` 1, `ignore-cross-compile` 1.
Observed generated pages include: `issue_30109/quux/trait.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
