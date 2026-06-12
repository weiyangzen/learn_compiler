# Research: sources/rust/tests/rustdoc-html/intra-doc/auxiliary/proc-macro-macro.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/auxiliary/proc-macro-macro.rs` is a small Rust crate or auxiliary crate named by `proc-macro-macro` with 35 source lines and 3 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_type="proc-macro"]`, `#[proc_macro_derive(DeriveA)]`, `#[proc_macro_derive(DeriveB)]`, `#[proc_macro_derive(DeriveTrait)]`, `#[proc_macro_attribute]`, `#[proc_macro_attribute]`.
Public surface under test: `function a_derive`, `function b_derive`, `function trait_derive`, `function attr_a`, `function attr_b`.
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

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `compile-flags:` 1, `force-host` 1, `no-prefer-dynamic` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
