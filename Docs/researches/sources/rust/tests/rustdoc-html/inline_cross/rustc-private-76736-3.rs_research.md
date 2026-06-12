# Research: sources/rust/tests/rustdoc-html/inline_cross/rustc-private-76736-3.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/rustc-private-76736-3.rs` is a small Rust crate or auxiliary crate named by `rustc-private-76736-3` with 19 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/76736.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Foo`, `re-export issue_76736_2::Bar`.
Rustdoc-test directives: aux-build:issue-76736-1.rs=1, aux-build:issue-76736-2.rs=1, compile-flags:=1, has=4.
Representative checks: `//@ compile-flags: -Zforce-unstable-if-unmarked`; `//@ aux-build:issue-76736-1.rs`; `//@ aux-build:issue-76736-2.rs`; `//@ has foo/struct.Foo.html`; `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'MaybeResult'`; `//@ has foo/struct.Bar.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ compile-flags: -Zforce-unstable-if-unmarked`
- `//@ aux-build:issue-76736-1.rs`
- `//@ aux-build:issue-76736-2.rs`
- `extern crate issue_76736_1`
- `extern crate issue_76736_2`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-76736-1.rs` 1, `aux-build:issue-76736-2.rs` 1, `compile-flags:` 1, `has` 4.
Observed generated pages include: `foo/struct.Foo.html`, `foo/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
