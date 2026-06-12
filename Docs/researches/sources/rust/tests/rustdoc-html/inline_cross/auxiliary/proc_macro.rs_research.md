# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/proc_macro.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/proc_macro.rs` is a small Rust crate or auxiliary crate named by `proc-macro` with 48 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: Generated doc comment / a proc-macro that swallows its input and does nothing. / a proc-macro attribute that passes its item through verbatim. / a derive attribute that adds nothing to its input. / Doc comment from the original crate.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_type="proc-macro"]`, `#![crate_name="some_macros"]`, `#[proc_macro_attribute]`, `#[proc_macro]`, `#[proc_macro_attribute]`, `#[proc_macro_derive(SomeDerive)]`, `#[proc_macro]`.
Public surface under test: `function some_proc_macro`, `function some_proc_attr`, `function some_derive`, `function reexported_macro`, `macro make_attr_macro`.
Rustdoc-test directives: compile-flags:=1, force-host=1, no-prefer-dynamic=1.
Representative checks: `//@ force-host`; `//@ no-prefer-dynamic`; `//@ compile-flags: --crate-type proc-macro`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ compile-flags: --crate-type proc-macro`
- `extern crate proc_macro`
- `use proc_macro::TokenStream`
- the `proc_macro` crate and proc-macro crate type support

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `force-host` 1, `no-prefer-dynamic` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
