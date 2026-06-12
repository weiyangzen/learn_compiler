# Research: sources/rust/tests/rustdoc-html/inline_cross/attributes.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/attributes.rs` is a small Rust crate or auxiliary crate named by `attributes` with 21 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: Ensure that we render attributes on inlined cross-crate re-exported items. / issue: <https://github.com/rust-lang/rust/issues/144004> / '#[unsafe(link_section = "__TEXT,__here")]' / '#[unsafe(export_name = "exonym")]'.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export attributes::no_mangle`, `re-export attributes::link_section`, `re-export attributes::export_name`, `re-export attributes::NonExhaustive`.
Rustdoc-test directives: aux-crate:attributes=attributes.rs=1, edition:2021=1, has=4.
Representative checks: `//@ aux-crate:attributes=attributes.rs`; `//@ edition:2021`; `//@ has 'user/fn.no_mangle.html' '//pre[@class="rust item-decl"]' '#[unsafe(no_mangle)]'`; `//@ has 'user/fn.link_section.html' '//pre[@class="rust item-decl"]' \`; `//@ has 'user/fn.export_name.html' '//pre[@class="rust item-decl"]' \`; `//@ has 'user/struct.NonExhaustive.html' '//pre[@class="rust item-decl"]' '#[non_exhaustive]'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-crate:attributes=attributes.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:attributes=attributes.rs` 1, `edition:2021` 1, `has` 4.
Observed generated pages include: `user/fn.no_mangle.html`, `user/fn.link_section.html`, `user/fn.export_name.html`, `user/struct.NonExhaustive.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
