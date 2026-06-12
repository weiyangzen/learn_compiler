# Research: sources/rust/tests/rustdoc-html/extern/duplicate-reexports-section-150211.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/duplicate-reexports-section-150211.rs` is a small Rust crate or auxiliary crate named by `duplicate-reexports-section-150211` with 20 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: Regression test for issue <https://github.com/rust-lang/rust/issues/150211>. / When a module has both `pub extern crate` and `pub use` items, / they should both appear under a single "Re-exports" section, / not two separate sections. / Verify there's exactly one Re-exports section header.

## Important APIs/Data Structures

Crate/item attributes: `#[doc(no_inline)]`.
Public surface under test: `re-export inner::SomeStruct`, `extern crate inner`.
Rustdoc-test directives: aux-build:pub-extern-crate.rs=1, count=1, has=4.
Representative checks: `//@ aux-build:pub-extern-crate.rs`; `//@ has duplicate_reexports_section_150211/index.html`; `//@ count - '//h2[@id="reexports"]' 1`; `//@ has - '//h2[@id="reexports"]' 'Re-exports'`; `//@ has - '//code' 'pub extern crate inner;'`; `//@ has - '//code' 'pub use inner::SomeStruct;'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:pub-extern-crate.rs`
- `extern crate inner`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:pub-extern-crate.rs` 1, `count` 1, `has` 4.
Observed generated pages include: `duplicate_reexports_section_150211/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
