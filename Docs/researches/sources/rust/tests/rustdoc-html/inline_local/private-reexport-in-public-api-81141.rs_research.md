# Research: sources/rust/tests/rustdoc-html/inline_local/private-reexport-in-public-api-81141.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/private-reexport-in-public-api-81141.rs` is a small Rust crate or auxiliary crate named by `private-reexport-in-public-api-81141` with 126 source lines and 32 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that if a private re-export is present in a public API, it'll be / replaced by the first public item in the re-export chain or by the private item. / https://github.com/rust-lang/rust/issues/81141.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `function bar`, `function bar2`, `function bar3`, `function bar4`, `function bar5`, `function bar6`, `function bar7`, `function bar8`, `function bar9`, `function bar10`, `function bar11`, `function bar12`, `function bar13`, `function bar14`, `function bar15`, `function make`, `struct Bar`, `struct Public`, `module external`, `re-export crate::bar::Bar as Whatever`.
Rustdoc-test directives: has=32.
Representative checks: `//@ has 'foo/fn.bar.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'pub fn bar() -> Bar'`; `//@ has 'foo/fn.bar2.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'pub fn bar2() -> Whatever'`; `//@ has 'foo/fn.bar3.html'`; `//@ has - '//*[@class="rust item-decl"]/code' 'pub fn bar3() -> Whatever4'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `use crate::bar::Bar as Alias`
- `use crate::Whatever as Whatever2`
- `use crate::Whatever2 as Whatever3`
- `use external::Public as Private`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `has` 32.
Observed generated pages include: `foo/fn.bar.html`, `foo/fn.bar2.html`, `foo/fn.bar3.html`, `foo/fn.bar4.html`, `foo/fn.bar5.html`, `foo/fn.bar6.html`, `foo/fn.bar7.html`, `foo/fn.bar8.html`, `foo/fn.bar9.html`, `foo/fn.bar10.html`, `foo/fn.bar11.html`, `foo/fn.bar12.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
