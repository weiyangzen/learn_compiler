# Research: sources/rust/tests/rustdoc-html/inline_cross/self-sized-bounds-24183.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/self-sized-bounds-24183.rs` is a small Rust crate or auxiliary crate named by `self-sized-bounds-24183` with 20 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/24183 / "fn modified(self) -> Self\ / Self: Sized".

## Important APIs/Data Structures

Crate/item attributes: `#![crate_type = "lib"]`, `#![crate_name = "usr"]`.
Public surface under test: `trait U`, `trait S`, `re-export issue_24183::U`, `re-export issue_24183::S`.
Rustdoc-test directives: aux-crate:issue_24183=issue-24183.rs=1, edition:=1, has=5, snapshot=1.
Representative checks: `//@ aux-crate:issue_24183=issue-24183.rs`; `//@ edition: 2021`; `//@ has usr/trait.U.html`; `//@ has - '//*[@class="rust item-decl"]' "pub trait U {"`; `//@ has - '//*[@id="method.modified"]' \`; `//@ snapshot method_no_where_self_sized - '//*[@id="method.touch"]/*[@class="code-header"]'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-crate:issue_24183=issue-24183.rs`
- `//@ edition: 2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:issue_24183=issue-24183.rs` 1, `edition:` 1, `has` 5, `snapshot` 1.
Observed generated pages include: `usr/trait.U.html`, `usr/trait.S.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
