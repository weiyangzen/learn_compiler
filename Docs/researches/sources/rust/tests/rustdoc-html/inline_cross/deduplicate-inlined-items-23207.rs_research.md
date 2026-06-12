# Research: sources/rust/tests/rustdoc-html/inline_cross/deduplicate-inlined-items-23207.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/deduplicate-inlined-items-23207.rs` is a small Rust crate or auxiliary crate named by `deduplicate-inlined-items-23207` with 13 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/23207.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_23207"]`.
Public surface under test: `re-export issue_23207_2::fmt`.
Rustdoc-test directives: aux-build:issue-23207-1.rs=1, aux-build:issue-23207-2.rs=1, count=1, has=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:issue-23207-1.rs`; `//@ aux-build:issue-23207-2.rs`; `//@ ignore-cross-compile`; `//@ has issue_23207/fmt/index.html`; `//@ count - '//*[@class="struct"]' 1`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:issue-23207-1.rs`
- `//@ aux-build:issue-23207-2.rs`
- `//@ ignore-cross-compile`
- `extern crate issue_23207_2`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-23207-1.rs` 1, `aux-build:issue-23207-2.rs` 1, `count` 1, `has` 1, `ignore-cross-compile` 1.
Observed generated pages include: `issue_23207/fmt/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
