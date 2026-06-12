# Research: sources/rust/tests/rustdoc-html/intra-doc/link-to-proc-macro.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/link-to-proc-macro.rs` is a small Rust crate or auxiliary crate named by `link-to-proc-macro` with 14 source lines and 2 rustdoc test directives.

Source comments/doc comments identify the local concern as: Link to [`my_macro`]. / regression test for https://github.com/rust-lang/rust/issues/91274.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[proc_macro]`.
Public surface under test: `function my_macro`.
Rustdoc-test directives: compile-flags:=1, has=1.
Representative checks: `//@ compile-flags: --crate-type=proc-macro`; `//@ has 'foo/index.html' '//a[@href="macro.my_macro.html"]' 'my_macro'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags: --crate-type=proc-macro`
- `extern crate proc_macro`
- the `proc_macro` crate and proc-macro crate type support

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `has` 1.
Observed generated pages include: `foo/index.html`, `macro.my_macro.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
